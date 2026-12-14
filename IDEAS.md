# Ideas

1. ~~Something around "metaframework is dead": that is consolidation at runtime. The future should be more build time, plus agents that can replicate certain setups. Verbose scaffolding is actually better; the default should be `eject` mode.~~
2. ~~Trash file-based routing. Prefer explicit route registration. The authoring experience can still feel implicit, but the framework should codegen that into explicit route code. File names and path conventions create weird constraints, including charset conflicts with the OS and framework-specific naming rules that leak into the product structure.~~

## Build Systems, Monorepos, and Static Analysis

3. Hermetic browser and visual-regression tests in Bazel: why E2E and VRT pipelines flake without hermetic browser toolchains and cache-friendly test boundaries.
4. Asset-first CDN delivery and build-time chunk manifests: collecting split feature chunks and static assets through build providers instead of ad-hoc public folders.
5. Fast local linting via DotSlash and Oxlint: replacing slow CI-only ESLint test targets with pre-packaged native linters in local hooks.
6. Dependency and bundle diets at scale: moving past routine version bumps to removing overlapping libraries, replacing heavy animation and icon packages, and enforcing shell-size thresholds.
7. Migrating an open-source repo's CI to Bazel while legacy CI keeps running: building Bazel-native pipelines in shadow without touching existing workflows, benchmarking p50/p90 wall time on the same commits across PRs, main, and merge queues while prioritizing time-to-signal over runner-hour cost (using RBE, fork-safe executor-only cache keys, and `bazel-diff` with declared inputs instead of git-base heuristics), burning down Bazel-only failures—stale `BUILD` files, flaky tests masked by legacy retries, uncached downloads, and non-hermetic paths or privileged test requirements—and retiring legacy jobs one by one after verifying detection with deliberately broken changes and a clean soak period.

## Feature Flags and Schema-First Contracts

8. Git-managed, TypeSpec-first feature flags over SaaS dashboards (Statsig, LaunchDarkly, GrowthBook): generating typed web and Rust server readers, compiling shared static audiences into flag values, deriving a binary's flag set from its reader dependencies, and serving precomputed flag bundles from edge caches.
9. Migrating an experimentation stack onto OpenFeature: decoupling product code from vendor SDKs, separating static subject metadata from runtime context, and preserving cohorts during rollout.
10. Schema compatibility gates in CI: validating API and flag contract evolution before deploy instead of discovering breaking changes in production.

## Internationalization at Scale

11. ~~Semantic i18n linting vs key-existence checks: catching concatenated sentences, unpluralized counts, hand-built date ranges, and hardcoded ARIA labels, and pushing reusable checks upstream into FormatJS.~~
12. Multi-platform localization pipelines: supporting web, Android XML, iOS native catalogs, and headless CMS sync with branch-scoped catalogs and paged editor reads.
13. Getting script, locale, and RTL details right in browsers: full `lang` subtags, locale-aware number and currency formatting, and isolating unpublished strings from public catalogs.

## Frontend Performance and Observability

14. Instrumenting Time-to-Value instead of generic page-load metrics: wiring product-level marks into RUM vitals, unlocking cross-origin resource timing with `Timing-Allow-Origin`, and attaching active flags to telemetry.
15. Client version-skew and refresh hygiene: stamping commit SHAs into HTML, clearing service worker caches on version upgrades, and keeping live streams and queued actions resilient across reconnects.

## Cross-Platform Delivery and Deployment

16. Cross-compiling and signing desktop apps in Bazel: packaging macOS DMG and Windows ARM64 installers, and decoupling native RPC reloads from the Electron dev loop.
17. Immutable rollbacks over emergency rebuilds: republishing retained bundles and serverless function versions during incidents while verifying rollback bytes and HTTP metadata.
18. Packaging single-image enterprise frontend builds: exporting signed OCI bundles and stripping unreleased or internal-only surfaces at build time.

## Open-Source Sync and Agent Workflows

19. Guarded two-way monorepo-to-OSS sync: exporting internal packages to public repos with preserved contributor attribution, credential-free standalone build verification, and provenance checks.
20. Designing repos for safe AI-assisted maintenance: colocated review guidance, deterministic codegen, and strict static checks so agents can reliably handle flag migrations, route sync, and i18n fixes.

## Data Fetching and Frontend Migrations

21. Moving a large React app off Relay's runtime while keeping GraphQL, `relay-compiler`-generated types, and React Query: rolling out in staged percentage ramps by hashed user bucket with cohort-tagged RUM, matching Relay's retry status codes (408, 503, 504) and timeout semantics so latency and error rates stay comparable, dropping HTTP `QUERY` (RFC 10008) for plain `POST` in the browser after proxies and native transports rejected non-standard methods, and splitting consumer removal into small independent, flow-verified PRs ahead of a final teardown.
