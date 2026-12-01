---
date: 2026-11-30
---

# Skip File-Based Routing

File-based routing earned its reputation. Drop a file into the right folder and you get a URL. No central route table to forget, no boilerplate to wire by hand.

I still think it is the wrong default.

A filesystem is a hierarchy for organizing source code, not a URL specification. Using directory names as a routing DSL saves a little typing up front and charges interest for the rest of the codebase's life.

The authoring experience can still feel automatic. A generator or coding agent can scaffold the page and register the route for you. The difference is what ends up in the repo: explicit route code instead of filesystem folklore.

## The Filesystem Is A Bad Routing DSL

URLs and filesystems do not share the same rules.

Operating systems reserve or reject characters that routing syntaxes naturally want, including `:`, `*`, `?`, `<`, `>`, and `|`. Case-insensitive filesystems on macOS and Windows treat `/Docs` and `/docs` differently from a Linux container in production. Path length limits and shell escaping get awkward fast once routes nest.

So every framework invents its own punctuation language to smuggle routing semantics through filenames: `[id]`, `[...slug]`, `[[...slug]]`, `$id`, `(group)`, `_layout`, `@slot`, `(.)modal`.

At that point you are not avoiding a routing DSL. You are writing one inside directory names, where your editor, shell, and type checker are least equipped to help you.

## Framework Naming Leaks Into Product Structure

The bigger cost is how file-based routing takes over codebase organization.

URL geometry rarely matches domain boundaries or team ownership. One product area might own a public landing page, a settings view, and an authenticated detail route under three different URL prefixes.

With file-based routing, you get two bad options:

- scatter one domain across the route tree so the folders match the URLs
- keep the real code elsewhere and turn the routes directory into thin wrapper files

Then come the escape hatches. You add parenthesized route groups so folders stop affecting URLs. You add underscore prefixes so colocated components, helpers, and tests do not accidentally become public endpoints. You learn a list of magic filenames for layouts, errors, loading states, and middleware.

Renaming a URL becomes a file move that ripples through imports and git history. Moving a component to a better package should not be a routing change.

## Register Routes Explicitly

Explicit route registration lets directories organize code and puts URL definitions in code, where TypeScript and static analysis can actually see them.

```ts
export const appRoutes = defineRoutes([
  {
    path: '/',
    component: () => import('./pages/HomePage'),
    sitemap: { changefreq: 'daily', priority: 1.0 },
  },
  {
    path: '/pricing',
    component: () => import('./pages/PricingPage'),
    sitemap: { changefreq: 'weekly', priority: 0.8 },
  },
  {
    path: '/blog/:slug',
    component: () => import('./pages/BlogPostPage'),
    sitemap: { source: 'cms-posts' },
  },
  {
    path: '/settings/:section',
    component: () => import('./pages/SettingsPage'),
    sitemap: false,
  },
] as const);
```

That solves several annoying problems at once. Route ordering is explicit instead of inferred from framework precedence rules. Route metadata such as sitemap inclusion, rendering mode, or access policy sits right next to the path instead of being split across sibling convention files.

The declaration format does not need to lock you into one runtime router either. A small adapter like `toSpaRoutes(appRoutes)` can convert the same route definitions into whatever client router or server matcher an app already uses.

## Generate Downstream Artifacts At Build Time

Once routes live in a predictable `defineRoutes` shape, the build graph can extract them at the AST level without executing application code.

```mermaid
flowchart LR
  source["defineRoutes() modules"] --> extract["AST extraction"]
  extract --> manifest["Generated route manifest"]
  manifest --> routes["Generated route lists & typed links"]
  manifest --> checks["Collision & ordering checks"]
  manifest --> seo["Sitemap & robots.txt"]
  manifest --> server["Server & proxy matchers"]
```

That generated route manifest replaces a lot of fragile hand-maintained glue:

- generated route lists and typed link helpers derived straight from the route source
- collision checks in CI that catch duplicate paths or silent shadowing across apps, with an explicit overlap policy where intentional
- sitemap and `robots.txt` generation driven by route metadata at build time instead of a separate list that drifts from production
- server and proxy matchers that stay synchronized with the routes the frontend actually serves

File-based routing can synthesize some of this inside a single framework. Explicit `defineRoutes` manifests work across multiple apps, subapps, and runtimes in one monorepo without forcing every surface onto the same metaframework.

## Implicit Authoring, Explicit Output

The strongest argument for file-based routing was always ergonomics. Nobody wants to hand-wire a new route across four files every time they add a page.

That is an authoring problem, not a reason to encode your route table in folder names.

A framework CLI, a build generator, or a coding agent can take "add a `/billing/invoices` page" and create the component, register the `defineRoutes` entry, regenerate the route manifest, and update the route tests.

The developer experience still feels automatic. The output is ordinary, diffable code. When a reviewer opens a pull request, the route path, ordering, metadata, and generated manifest diff are all visible in one place.

## The Practical Line

File-based routing is fine for a small site where URLs and files genuinely map one to one.

Once an application spans multiple teams, domains, or deployment surfaces, the filesystem stops being a shortcut and starts being a constraint you constantly work around.

Use directories to organize code. Register routes explicitly with a shared primitive like `defineRoutes`. Let the build extract route manifests, enforce collision checks, and generate sitemaps. And if writing the registration feels tedious, let the framework or an agent generate the explicit code for you.
