# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

<!--
  These ARE the release notes. One SHORT line per entry, written for a user.
  ONLY EVER EDIT THE [Unreleased] SECTION: every versioned section shipped with
  a release and is immutable. publish.yml (duplocloud/version-bump) rolls
  [Unreleased] into a dated version section at release time.
-->

## [Unreleased]

### Changed

- `n8n.js` loads `@n8n/chat` 1.48.8 (was 1.46.5).

## [0.0.10] - 2026-11-25

### Added

- `k8s.css` styles the k8s-* views' markup under `.kd.k8s-view`, themed from the `--kd-*` properties.
- `k8s.js`: `registerViewHelpers(context)` registers the views' events and Events-tab Handlebars helpers.
- Theme properties `--kd-accent` (Grafana's purple) and `--kd-contrast` (text on a toned fill).

## [0.0.9] - 2026-11-16

### Added

- `kd.js`: `<kd-shelf>` shows picture cards, posters or faces, in one sideways-scrolling row or a wrapping grid.
- `kd.js`: `<kd-feature>` shows one thing at length: a big picture beside its title, facts, tags, text, actions and people.
- `kd.js`: `rememberVariables` keeps a dashboard's search in the browser and restores it when a link carries none.
- `kd.js`: `submitOnEnter` makes Enter in a form panel press its Submit button.

### Changed

- `n8n.js` loads `@n8n/chat` 1.46.5 (was 1.42.6).
- `n8n.js` loads `@n8n/chat` 1.42.6 (was 1.41.5).
- `n8n.js` loads `@n8n/chat` 1.41.5 (was 1.41.3).

### Security

- `kd.js`: `<kd-markdown>` sanitises with DOMPurify 3.4.17 (was 3.4.16, GHSA-cg2g-xh64-v4q7 and two more).

## [0.0.8] - 2026-10-10

### Added

- `kd.js`: `<kd-accordion>` shows collapsible sections on one page; empty ones start folded, and what is open is remembered.
- `kd.js`: `<kd-split>` lists items on the left and shows the selected one on the right, by click or arrow keys.

### Changed

- `kd.css`: `.cols` fits its cards to the row instead of leaving empty columns.

## [0.0.7] - 2026-10-10

### Added

- `kd.js`: `<kd-status>` shows the health of anything as a headline and a strip of toned check badges.
- `kd.js`: `<kd-card>` is a bordered block with a tone accent, a header, a state line and a body.
- `kd.js`: `<kd-reveal>` shows or hides every `<kd-mask>` in its container at once.
- `kd.js`: `<kd-sheet layout="grid">` lays rows out as label-over-value tiles, and `mono` sets keys in monospace.
- `kd.js`: `<kd-table>` takes row-header columns and a `blank` placeholder for empty cells.
- `kd.js`: `age` and `duration` for any dashboard (`k8s.js` still exports them).
- `kd.css`: `.cols`, `.tiles`, `.parts`/`.part` layouts and `h3`, `.label`, `.mono`, `.sub`, `.none` text.

### Changed

- `k8s.js`: `conditions()` returns `<kd-status>` checks, and `<kd-k8s-object>` shows conditions as status badges.
- `kd-sheet` renders nothing when every row is empty.

### Fixed

- `kd.css`: `.badge` (and the new `.label`) undo Grafana's global `.badge, .label` style: no grey background or text shadow.

## [0.0.6] - 2026-10-08

### Added

- `kd.js`: `<kd-markdown>` renders GitHub-flavoured markdown with marked, sanitised by DOMPurify, code fences highlighted.
- `kd.js`: `<kd-code>` highlights source with highlight.js, line numbers and copy, loading only the languages it shows.
- `kd.js`: `<kd-files>`, a file explorer over a provider, and `<kd-file>`, one file with the right renderer.
- `kd.js`: `feed(context, map)` themes a panel and hands its elements their data in one call.
- `github.js`: git tree entries, GitHub URLs, code-server activity and Claude edits per file, and code-server's path hash.

## [0.0.5] - 2026-10-08

### Changed

- `n8n.js` loads `@n8n/chat` 1.41.3 (was 1.39.2), npm's current `latest`.
- `@n8n/chat`'s version is `package.json`'s optional peer dependency instead of a constant, and a weekly workflow opens a PR when npm's `latest` moves.

## [0.0.4] - 2026-10-07

### Added

- `kd.js`: the generic elements `kd-pill`, `kd-bar`, `kd-sheet`, `kd-groups`, `kd-data`, `kd-tabs`, `kd-meter`, `kd-steps`, `kd-table`, `kd-mask`, `kd-link` and `kd-tile`.
- `kd.js`: Grafana page helpers for variables, the time range, the refresh picker, rows and tabs, focusing a panel and fitting a panel to its content.
- `kd.js`: `kdjson` and `registerHelpers` for passing data to an element from Handlebars.
- `openapi.js`: `<kd-schema>` renders any OpenAPI v3 or JSON Schema kubectl-explain style, lazily, with every keyword and Kubernetes extension.
- `openapi.js`: `normalize`, a schema model with `$ref` and `allOf` resolved, for building more schema tools.
- `k8s.js`: `<kd-k8s-object>`, `<kd-k8s-ref>` and `<kd-k8s-events>`, plus the mapping from Kubernetes objects onto the core elements.
- `n8n.js`: `mount(config)`, the n8n agent chat tile, so the library panel keeps only its settings.

## [0.0.3] - 2026-10-07

### Fixed

- The release publishes to npm; v0.0.2 was tagged but never reached npm, so 0.0.3 is the first CI release.

## [0.0.2] - 2026-10-07

### Added

- `@kubed.io/cdn` on npm, served by jsDelivr: TypeScript built into ES modules, one entry per domain.
- `kd.js`: `applyTheme(element, theme)` maps Grafana's live theme onto `--kd-*` custom properties and `data-theme`.
- `kd.js`: `followTheme(element)` themes an element from Grafana's runtime and follows a live theme switch.
- `kd.js`: `define(name, element)` registers a custom element once per page and warns when another version owns the tag.
- `kd.css`: text, links, tables, badges, code and cards for `.kd` panels, in both Grafana themes.
