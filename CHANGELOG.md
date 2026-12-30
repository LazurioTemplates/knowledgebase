# Changelog: knowledgebase

A release is an annotated tag `v<semver>` with a GitHub Release; the version
is independent of the App generation ([`docs/extending.md`](docs/extending.md)).

## Unreleased

## 0.4.1 — 2026-12-30

### For whoever runs it

- Bun 1.5.0 instead of 1.4.4, which has a published advisory rated high
  (GHSA-p268-p2w7-qr8x, fixed in 1.4.5). The version stands only in
  `app/v2/package.json`; the CI reads it from there. The App does not change.
- The CI runs on Linux only. `.github/workflows/windows.yml` is gone, and so
  is the test that every path checks out on Windows. An Organization that
  wants its App checked on Windows keeps that workflow as its own.

## 0.4.0 — 2026-11-30

### For whoever runs it

- The stack profile release `content@2027.04`: `@lazurio/module-kit` v0.7.0
  instead of v0.6.0, without the new DEV frame: Astro renders its pages
  without Vite's `transformIndexHtml`, which the frame's plugin needs.
  Nothing people see changes, and nothing in an adopted copy's own files;
  take it by merging the tag.

## 0.3.0 — 2026-11-24

### For whoever runs it

- The stack profile release `content@2027.02`: `@lazurio/module-kit` v0.6.0
  instead of v0.4.0. Nothing people see changes, and nothing in an adopted
  copy's own files; take it by merging the tag.

## 0.2.0 — 2026-11-18

On the stack profile `content@2026.12`, and ready as an Application of an
Organization (Lazurio decision 0249, Module Standard `MS-19`): a read-only App
whose content changes only in the Module.

### For whoever runs it

- `@lazurio/module-kit` v0.4.0 (profile release `2026.12`); nothing else
  changes. `lazurio module readiness` reports `ready-for-live` with the host
  condition `static-app`: it becomes an Application once the application host
  serves static Applications.

## 0.1.0 — 2026-11-09

### For people

- A knowledge base in Czech or English with six sections: About the
  Organization, People and roles, Processes and procedures, Procedures for
  agents, Glossary and Decisions (O Organizaci, Lidé a role, Procesy a
  postupy, Postupy pro agenty, Slovník, Rozhodnutí). Every section has an
  overview with what belongs there and the outline of a page.
- One language on every screen: the interface and the pages follow the
  language of the knowledge base, Czech unless the Organization works in
  English.
- Two starts: the invented Organization Example with one page in every
  section, each marked by a banner, or an empty start that keeps only the
  structure (`bun run start:empty`).
- Under the title of a page its description, then its other details in
  words: whether it is valid, who keeps it true, when it was last confirmed,
  other names of a term, its sources, and for a decision who decided, when,
  and what replaced it.
- Search across all pages, including the other names of terms.
- The look of the Organization's design system, light and dark.

### For Organizations and agents

- **Content beside the App.** The pages are Markdown in
  `data/v2/docs/<language>/`; the structure is declared in
  `data/v2/knowledgebase.json` (the language shown and, per language, root
  pages and sections with their `kind`). The App refuses content outside it
  and builds the navigation from the files, so a new page needs no
  navigation change.
- **Czech and English.** The structure, the example and the App's own words
  in both languages; `bun run start:language <cs|en>` keeps the
  Organization's. Lazurio passes no language to a module yet
  (Lazurio/LazurioPlatform#909), so the adoption records it from the
  Folder's profile.
- **Skills for agents** in `.agents/skills/` with the `.claude/skills/`
  mirror: `knowledgebase-search` (search before answering and name the page),
  `knowledgebase-write-procedure`, `knowledgebase-record-decision`,
  `knowledgebase-add-term`.
- **Content rules** that name the page and what to do: placement and file
  names, Markdown pages only (`.md`), links that resolve, no link from own
  content to an example, numbered decisions with date and author, replaced
  decisions marked outdated, no term defined twice. Links are read by a
  Markdown parser with the grammar the site renders (micromark with GFM and
  Starlight's directives, raw HTML with `parse5`), and a build test compares
  them with the links Starlight renders.
- **Design system as a package**: `design-system` on the released tag
  `github:LazurioTemplates/design-system#v2.0.0`. Starlight takes its styles
  (in a cascade layer before Starlight's own) and its tokens: colours of both
  themes, fonts and type scale; the status of a page is its `Badge`, the
  favicon its brand's logo. An Organization changes only the dependency to
  its own design system. Tests check that every token named exists in the
  package and that the text Starlight draws reaches WCAG AA contrast in both
  themes.
- **One gate:** `bun run check` runs the type check, Biome and every test
  (structure and content of each language, the starts, the design system
  and its contrast, skills, Windows paths, template contract, start and the
  build of each language). CI runs it on Linux, and on Windows for
  changes of the App.
- **Stack:** Bun 1.4.4, Astro 7.4.5, Starlight 0.42.8, `@astrojs/check`
  0.9.12, TypeScript 6.0.3, Biome 2.6.4, `@lazurio/module-kit` 0.2.0; every
  version exact.
- Documents: `docs/adoption.md`, `docs/extending.md`, `ARCHITECTURE.md`, and
  Marketplace screens in `docs/screenshots/cs/` and `docs/screenshots/en/`.

### Source

Born from the plan of `lazurio module create --stack astro-starlight` of
LazurioPlatform `main`, with a fresh history. The general structure and rules
come from the public LazurioExampleOrganization/knowledgebase (Astro 5.18,
Starlight 0.37), without its content. The Organization identity is
placeholders (`company` `REPLACE-WITH-ORG-NAME`, runtime id
`replace-with-org-slug-knowledgebase-v2`, port lease 24972, the scaffold's
default for this module in the pool of the templates).

### For adopted modules

Nothing yet: this is the first release.
