---
date: 2026-12-02
---

# Lint i18n Semantics, Not Just Keys

Key-existence checks earned their place in localization pipelines. Diff the source catalog against every locale file, fail CI if a key is missing or orphaned, and move on.

They still miss most real localization bugs.

A key-existence check only tells you that a string has an entry in JSON. It says nothing about whether the source string can actually be translated cleanly into Japanese, Polish, or Arabic. You can have 100% key coverage and still ship broken grammar, mangled date ranges, and English screen-reader labels.

The fix is moving checks upstream into source code: linting both the JSX/TypeScript AST and the parsed ICU MessageFormat AST before a bad string ever reaches a translator.

## Key Checks Validate Storage, Not Meaning

Most teams treat i18n verification as a catalog sync problem. Every key in `en.json` exists in `fr.json` and `ja.json`, every placeholder name matches, and CI goes green.

The problem is that translators only see the source strings you hand them. If the source code splits a sentence across two keys, hardcodes a plural noun next to a number, or stitches two formatted dates together with a hyphen, no translation workflow can rescue it. The bug is already baked into the code.

By the time a linguist or native speaker flags it in production, fixing it means changing component code, re-extracting messages, re-translating every locale, and waiting for another release.

## Four Bugs That Pass Every Key Check

Most recurring source i18n defects fall into four patterns. Every one of them sails past a key-existence check.

### Concatenated Sentences

Splitting a sentence into fragments forces every target language into English word order:

```tsx
// Bad: fragments with trailing space break word order and case agreement
<>
  <FormattedMessage id="deletedPrefix" defaultMessage="Deleted " />
  <FormattedMessage id="fileLabel" defaultMessage="{count} files" values={{ count }} />
</>

// Good: one complete ICU message
<FormattedMessage
  id="deletedFiles"
  defaultMessage="Deleted {count, plural, one {# file} other {# files}}"
  values={{ count }}
/>
```

Leading or trailing whitespace inside a message and placeholders glued directly onto adjacent words are reliable red flags that a string is being concatenated outside the message. In `eslint-plugin-formatjs`, `formatjs/prefer-full-sentence` catches these fragment boundaries directly on the parsed ICU AST.

### Unpluralized Counts

Writing `"{count} files"` or `"{count, number} {label}"` assumes a single plural form, or worse, assumes a dynamic noun fragment can agree with a number in every language. English has two plural categories (`one` and `other`). Polish, Russian, and Arabic have several, and the noun inflection changes with the count.

```tsx
// Bad: hardcoded plural noun outside an ICU plural selector
intl.formatMessage(
  { id: 'searchResults', defaultMessage: '{count} results' },
  { count },
)

// Good: ICU plural with # so every locale can supply its own categories
intl.formatMessage(
  {
    id: 'searchResults',
    defaultMessage: '{count, plural, one {# result} other {# results}}',
  },
  { count },
)
```

`formatjs/no-count-without-plural` flags count-like placeholders followed by an English plural noun or a second placeholder instead of a `plural` selector. Paired with `formatjs/enforce-plural-rules` and `formatjs/no-missing-icu-plural-one-placeholders`, it catches missing categories and forgotten `#` placeholders before extraction.

### Hand-Built Date Ranges

Formatting two dates separately and joining them with a dash looks harmless in English and breaks almost everywhere else:

```tsx
// Bad: hardcoded separator, repeated month/year, wrong direction in RTL
const range = `${intl.formatDate(start, { month: 'short', day: 'numeric' })} - ${intl.formatDate(end, { month: 'short', day: 'numeric', year: 'numeric' })}`

// Good: native Intl.DateTimeFormat.prototype.formatRange via react-intl
<FormattedDateTimeRange
  from={start}
  to={end}
  month="short"
  day="numeric"
  year="numeric"
/>
```

`FormattedDateTimeRange` and `intl.formatDateTimeRange` delegate to `Intl.DateTimeFormat.prototype.formatRange`. The platform handles locale-appropriate separators, collapses redundant month or year fields (`May 3–5, 2026` instead of `May 3 - May 5, 2026`), and respects script conventions (`2026年5月3日〜5日` in Japanese). Key checks never see this because no message key was involved in the first place.

### Hardcoded ARIA Labels

Teams often localize visible copy and forget accessibility attributes. Screen-reader users in non-English locales end up hearing English labels for buttons, dialogs, and icons:

```tsx
// Bad: visible icon is fine, screen reader gets hardcoded English
<button aria-label="Close dialog" onClick={onClose}>
  <CloseIcon />
</button>

// Good: ARIA label flows through the same message catalog
<button
  aria-label={intl.formatMessage({
    id: 'closeDialog',
    defaultMessage: 'Close dialog',
  })}
  onClick={onClose}
>
  <CloseIcon />
</button>
```

`formatjs/no-literal-string-in-jsx` checks `aria-label`, `aria-description`, `aria-details`, `aria-errormessage`, `placeholder`, `title`, and `img[alt]` by default. Turning it on closes the accessibility gap without maintaining a custom prop list.

## Lint Both The Code AST And The ICU AST

Effective i18n linting needs two passes over the same source file: one on the JSX/TypeScript tree and one on the parsed ICU message inside each descriptor.

```mermaid
flowchart LR
  source["TSX / TS source"] --> jsAst["JS & JSX AST"]
  source --> icuAst["ICU MessageFormat AST"]
  jsAst --> jsxChecks["Literal JSX text, ARIA props, date range helpers"]
  icuAst --> icuChecks["Full sentences, plural rules, valid ICU, placeholders"]
  jsxChecks --> catalog["Clean extracted catalog"]
  icuChecks --> catalog
  catalog --> locales["Translation & locale bundles"]
```

In practice, that starts as a small ESLint config using `eslint-plugin-formatjs`:

```ts
import formatjs from 'eslint-plugin-formatjs'

export default [
  {
    plugins: { formatjs },
    rules: {
      'formatjs/no-invalid-icu': 'error',
      'formatjs/enforce-placeholders': 'error',
      'formatjs/prefer-full-sentence': 'error',
      'formatjs/no-count-without-plural': 'error',
      'formatjs/enforce-plural-rules': ['error', { one: true, other: true }],
      'formatjs/no-literal-string-in-jsx': 'error',
    },
  },
]
```

Every rule here runs locally in the editor and in CI on the exact line the author just wrote. No round-trip through a translation vendor, no stale review checklist hoping a human remembers to check `aria-label`.

## Push Reusable Checks Upstream

When a team hits a recurring i18n bug, the default reflex is to write a local lint rule or add a note to a PR review guide.

That works for repo-specific policy: brand names that should never be translated, domain glossary terms, or custom wrapper components. It is a poor home for general localization rules.

Local rules silently drift, miss ICU edge cases like nested tags or ordinal branches, and force every other team using FormatJS to rediscover the same bugs from scratch.

Pushing general checks upstream into `eslint-plugin-formatjs` pays off in both directions:

- rules share `@formatjs/icu-messageformat-parser` instead of fragile regexes over raw strings
- edge cases like acronyms, ordinal affixes, and nested `plural` branches get hardened across many real codebases
- fixes land once and protect every consumer that upgrades the plugin

If a check depends only on ICU MessageFormat grammar, standard `Intl` APIs, or HTML/ARIA semantics, it does not belong in a private repo. It belongs in the upstream linter.

## The Practical Line

Keep your key-existence checks. Missing and orphaned keys are still real bugs, and catalog validation is cheap.

Just stop treating catalog coverage as proof of localization quality. Enforce semantic rules on source code: complete sentences, ICU plurals for counts, `formatDateTimeRange` for date intervals, and localized ARIA attributes. Then upstream the reusable checks into FormatJS so the right pattern is automatic for everyone.
