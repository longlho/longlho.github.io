---
date: 2026-12-15
---

# Lint i18n Semantics, Not Just Keys

Key-existence checks earned their place in localization pipelines. Diff the source catalog against every locale file, fail CI if a key is missing or orphaned, and move on.

They still miss most real localization bugs.

A key-existence check only proves that a string has an entry in JSON. It says nothing about whether that string can be translated cleanly into Japanese, Polish, or Arabic. You can have 100% key coverage and still ship broken grammar, mangled date ranges, and English screen-reader labels.

The fix is moving checks upstream into source code: linting both the JSX/TypeScript AST and the parsed ICU MessageFormat AST before a bad string ever reaches a translator.

## Key Checks Validate Storage, Not Meaning

Catalog diffs catch missing keys and mismatched placeholder names. They cannot catch bugs baked into the source string itself.

Translators only see the strings you extract. If a component splits one sentence across two keys, hardcodes a plural noun next to a number, or stitches two formatted dates together with a hyphen, no translation workflow can rescue it.

By the time a linguist or native speaker flags the result in production, fixing it means rewriting component code, re-extracting messages, re-translating every locale, and waiting for another release.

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

Leading or trailing whitespace inside a message and placeholders glued directly onto adjacent words are reliable signs of string concatenation outside the message. In `eslint-plugin-formatjs`, `formatjs/prefer-full-sentence` catches these fragment boundaries on the parsed ICU AST.

### Unpluralized Counts

Writing `"{count} files"` or `"{count, number} {label}"` assumes a single plural form—or worse, assumes a separate noun placeholder can inflect to agree with a number in every language. English has two plural categories (`one` and `other`). Polish, Russian, and Arabic have several, and the noun inflection changes with the count.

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

`formatjs/no-count-without-plural` flags count-like placeholders followed by an English plural noun or a second argument placeholder instead of a `plural` selector. Paired with `formatjs/enforce-plural-rules`, `formatjs/no-plural-one-without-count`, and `formatjs/no-missing-icu-plural-one-placeholders`, it catches missing categories, `one` branches that drop `#` (which breaks languages like Russian and French where `one` matches numbers besides 1), and hardcoded `1`s before extraction.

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

`FormattedDateTimeRange` and `intl.formatDateTimeRange` delegate to `Intl.DateTimeFormat.prototype.formatRange`. The platform picks locale-appropriate separators, collapses redundant fields (`May 3–5, 2026` in English, `3.–5. Mai 2026` in German), and follows locale formatting conventions (`2026/05/03～2026/05/05` in Japanese). Key checks never see hand-built ranges because no message key was involved.

### Hardcoded ARIA Labels

Teams often localize visible copy and miss accessibility attributes. Screen-reader users in non-English locales end up hearing English labels for buttons, dialogs, and icons:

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

`formatjs/no-literal-string-in-jsx` checks `aria-label`, `aria-description`, `aria-details`, `aria-errormessage`, `placeholder`, `title`, and `img[alt]` by default. Enabling it closes the accessibility gap without maintaining a custom prop list.

## Lint Both The Code AST And The ICU AST

Effective i18n linting needs two passes over the same source file: one on the JSX/TypeScript tree and one on the parsed ICU message inside each descriptor.

```mermaid
flowchart LR
  source["TSX / TS source"] --> jsAst["JS & JSX AST"]
  source --> icuAst["ICU MessageFormat AST"]
  jsAst --> jsxChecks["Literal JSX text, ARIA props, message descriptors"]
  icuAst --> icuChecks["Full sentences, plural rules, valid ICU, placeholders"]
  jsxChecks --> catalog["Clean extracted catalog"]
  icuChecks --> catalog
  catalog --> locales["Translation & locale bundles"]
```

In practice, that starts as a small flat ESLint config using `eslint-plugin-formatjs`:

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
      'formatjs/no-plural-one-without-count': 'error',
      'formatjs/no-literal-string-in-jsx': 'error',
    },
  },
]
```

Every rule runs in the editor and CI on the exact line the author just wrote—no vendor round-trip, and no review checklist hoping someone remembers to check `aria-label`.

## Push Reusable Checks Upstream

When a team hits a recurring i18n bug, the reflex is to write a local lint rule or add a bullet to a PR review guide.

That fits repo-specific policy: brand names that should never be translated, domain glossary terms, or custom wrapper components. It is a poor home for general localization rules.

Local rules drift, miss ICU edge cases like nested tags or ordinal branches, and force every other FormatJS team to rediscover the same bugs.

Pushing general checks upstream into `eslint-plugin-formatjs` pays off in both directions:

- rules share `@formatjs/icu-messageformat-parser` instead of fragile regexes over raw strings
- edge cases like acronyms, ordinal affixes, and nested `plural` branches get hardened across many codebases
- fixes land once and protect every consumer that upgrades

If a check depends only on ICU MessageFormat grammar, standard `Intl` APIs, or HTML/ARIA semantics, it belongs in the upstream linter, not a private repo.

## The Practical Line

Keep your key-existence checks. Missing and orphaned keys are still real bugs, and catalog validation is cheap.

Just stop treating catalog coverage as proof of localization quality. Enforce semantic rules on source code: complete sentences, ICU plurals for counts, `formatDateTimeRange` for date intervals, and localized ARIA attributes. Then upstream the reusable checks into FormatJS so the right pattern is automatic for everyone.
