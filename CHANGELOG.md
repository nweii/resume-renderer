# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), written for an agent porting changes into a diverged downstream copy.

- Tag each entry **Kernel** or **Surface**, and add **Breaking** only when a change breaks downstream copies. Kernel covers the schema contract, template registry interface, print pipeline, and representation endpoints. Surface covers templates, section-kind vocabulary, themes, content, and repo conventions. Demo content is its own layer and stays non-breaking.
- Close each release with a **Port** section addressed to the porting agent.

Versions follow 0.x semver by severity. A minor bump includes at least one breaking kernel change, and a patch bump covers additive or surface changes.

## Unreleased

## 0.3.1 - 2026-11-30

### Changed

- **Surface** · Expanded `README.md` with a feature overview, CLI command reference, upstream update guide, MCP setup via `mcp add`, doc links, and the corrected header contact shape. `README.md`.

### Security

- **Surface** · Upgraded `next` and `eslint-config-next` from `16.2.4` to `16.4.6`, pulling `sharp` `0.35.5`, past the October and November 2026 advisories: `use cache` RCE, SVG-through-`sharp` RCE CVE-2026-96889, Server Actions DoS, Cache Components disclosure GHSA-mfr8-8qww-v76h, and six medium-severity fixes. `package.json`, `bun.lock`.

### Fixed

- **Surface** · Added `@types/bun` to dev dependencies so `next build` resolves `bun:test` imports, and typed the CLI test helper's `json()` return value as `unknown`. `package.json`, `bun.lock`, `cli/repo.test.ts`.

### Port

- **Security upgrade.** Deployed copies publish static exports without a Next.js server runtime, so the server advisories are unreachable in production. Upgrade anyway if you add server routes or want clean dependencies: set `frozenLockfile = false` in `bunfig.toml`, run `bun add next@16.4.6` and `bun add -d eslint-config-next@16.4.6 @types/bun`, and restore `frozenLockfile = true`.
- **Type-check fix.** If `next build` fails on test files, install `@types/bun` and type any CLI JSON test parser as `unknown`.

## 0.3.0 - 2026-09-23

### Added

- **Kernel** · **Breaking** · Added two general section kinds, `list` and `entries`, so sections outside the named kinds render under their own labels across every template. `lib/schema.ts`, `templates/baseline/index.tsx`, `docs/schema-contract.md`, `README.md`, `CONTEXT.md`, `AGENTS.md`.
- **Kernel** · Parsed unknown markdown `## ` labels by structure so `### ` entries map to `entries` and bullets alone map to `list`, writing kind markers only when structure would read back differently. `lib/resume-markdown.ts`, `docs/markdown-dialect.md`, `cli/contract/generate.ts`, `skills/resume-intake/SKILL.md`.

### Fixed

- **Surface** · Updated the `organization` field description to state what the field holds rather than how one template renders it. `lib/schema.ts`, `docs/schema-contract.md`.

### Port

- **Schema and templates.** Existing JSON and markdown files remain valid. Copy `listSection`, `generalEntry`, `entriesSection`, and the shared `organization` field from `lib/schema.ts`, add both kinds to `sectionSchema`, and add matching arms to every template in `templates/index.ts`. Guard optional `bullets` in your `entries` handler since an `entries` item may omit them, as `templates/baseline/index.tsx` does:

```tsx
case "skills":
case "list":
  return (
    <SectionShell key={key} label={section.label}>
      <BulletList bullets={section.bullets} />
    </SectionShell>
  );
// ...
case "experiences":
case "entries":
  return (
    <SectionShell key={key} label={section.label}>
      <div className="space-y-[8pt]">
        {section.entries.map((entry, index) => <Entry key={index} {...entry} />)}
      </div>
    </SectionShell>
  );
```

- **Markdown dialect.** Copy `lib/resume-markdown.ts` whole if yours stays unmodified. Otherwise add `list: []` and `entries: []` rows to `sectionKindLabels`, add `structuralKinds` and `impliedKind`, call `impliedKind` in `renderSection` and `openSection` with `sectionHasEntry`, and delete `unresolved` and `settleLabel`. Copy the `Sections` rules from `docs/markdown-dialect.md` while keeping your own label table.
- **Contract sync.** Run `bun run cli contract` and commit the updated `docs/schema-contract.md`.

## 0.2.1 - 2026-09-07

### Added

- **Kernel** · Added `cli/check/version.ts` so `check` fails when `package.json` lags the newest changelog release, matching `resume --version`. `cli/check/version.ts`, `cli/check/index.ts`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.
- **Kernel** · Added `variant create --theme <id>` defaulting to the template id, validated `--template` against registered templates at runtime, and printed the theme in `variant list`. `cli/variant/create.ts`, `cli/variant/index.ts`, `README.md`, `AGENTS.md`.

### Changed

- **Kernel** · Trimmed `update` output so each changelog section travels once in `releases[].section` and `message` keeps only the summary and closing command. `cli/update/index.ts`.
- **Kernel** · Scoped `update` and `doctor` upstream tag fetches into `refs/remotes/upstream/tags/*` instead of local `refs/tags/*`, preventing local tag collisions and accidental pushes. `cli/update/index.ts`, `cli/doctor/index.ts`.
- **Kernel** · Seeded `.upstream-reviewed` from the newest release heading in `CHANGELOG.md` during `setup` and first `update` runs so fresh template copies start current. `cli/update/index.ts`, `cli/setup/index.ts`, `cli/doctor/index.ts`, `README.md`, `AGENTS.md`, `.gitignore`.
- **Kernel** · Resolved all CLI file reads, subprocesses, and module imports against the working directory's git root via `cli/repo.ts`, allowing out-of-tree invocations against downstream copies. `cli/repo.ts`, `cli/check/`, `cli/contract/`, `cli/doctor/index.ts`, `cli/deploy/wrangler.ts`, `cli/setup/index.ts`, `cli/variant/`, `README.md`, `AGENTS.md`.
- **Surface** · Accepted `—`, `-`, `|`, and `,` alongside `·` between `**organization**` and `*dateRange*` when parsing markdown entries while still writing `·`. `lib/resume-markdown.ts`, `docs/markdown-dialect.md`.

### Port

- **Upstream tag tracking.** Copy `cli/update/index.ts`, add the `reviewUpstream()` call in `cli/doctor/index.ts`, and add `seedMarker` in `cli/setup/index.ts`. Delete any upstream tags already imported into local `refs/tags/*` with `git tag -d`, and seed custom copies manually with `bun run cli update --reviewed <tag>`.
- **Repo-root resolution.** Copy `cli/repo.ts`, replace `import.meta`-relative paths and relative reads in `cli/` with `repoPath(...)`, pass `cwd: repoRoot()` to git, bun, and wrangler subprocesses, and switch static `@/lib/...` or `@/templates` value imports to `loadRepoModule(...)` as in `cli/check/variants.ts`, `cli/contract/generate.ts`, and `cli/variant/create.ts`. Read markdown files from disk in `check` because `bunfig.toml` `[loader]` reads from the working directory, and port `cli/repo.test.ts` as the guard.
- **Version check.** Copy `cli/check/version.ts`, wire it into `cli/check/index.ts`, read `version` from `package.json` in `cli/index.ts`, and update `package.json` in each release commit.
- **Theme binding.** Update `addVariantToRegistry` to accept a fifth `themeId` parameter defaulting to `templateId`, add `--theme` to `cli/variant/index.ts`, and validate `--template` dynamically against `templates/index.ts`.

## 0.2.0 - 2026-09-07

### Added

- **Surface** · Added `VISION.md` with project tenets and linked it from `AGENTS.md`. `VISION.md`, `AGENTS.md`.
- **Kernel** · Added opt-in headless Chrome PDF rendering via `bun run pdf` into gitignored `out/`. `scripts/print-pdf.ts`, `scripts/render-pdf.ts`, `package.json`, `public/_headers`.
- **Surface** · Added a manual-trigger GitHub Actions workflow that builds, prints PDFs, and deploys to Cloudflare Workers. `.github/workflows/deploy.yml`.
- **Surface** · Added `wrangler.jsonc`, the `deploy` package script, and the agent setup prompt. `wrangler.jsonc`, `package.json`, `README.md`, `AGENTS.md`.
- **Surface** · Documented the working-copy editing loop, gitignored `working/` directory, lifecycle rules, and declared surfaces table. `.gitignore`, `AGENTS.md`, `README.md`.
- **Kernel** · Added the `resume` CLI on `incur` starting with `check` for schema validation across registered variants. `cli/`, `package.json`, `bun.lock`, `README.md`, `AGENTS.md`.
- **Kernel** · Added `cli/contract/` and `docs/schema-contract.md` with `.describe()` schema annotations, enforced for freshness by `check`. `cli/contract/`, `cli/check/contract.ts`, `cli/check/index.ts`, `cli/index.ts`, `lib/schema.ts`, `docs/schema-contract.md`, `AGENTS.md`.
- **Kernel** · Added `resume update` to fetch `upstream` releases and track reviewed tags in `.upstream-reviewed`. `cli/update/`, `cli/index.ts`, `.gitignore`, `AGENTS.md`.
- **Kernel** · Added `resume variant create` and `resume variant list` for scaffolding and inspecting registered routes. `cli/variant/`, `cli/index.ts`, `README.md`, `AGENTS.md`.
- **Surface** · Added `skills/resume-intake/SKILL.md` and wired bundled skills into `skills add`. `skills/resume-intake/SKILL.md`, `cli/index.ts`, `.gitignore`, `README.md`, `AGENTS.md`.
- **Surface** · Enforced the changelog contract in `check` using `## Unreleased` entries or `no-changelog: <reason>` trailers. `cli/check/changelog.ts`, `README.md`, `AGENTS.md`.
- **Kernel** · Added `resume setup` for idempotent Cloudflare auth, `wrangler.jsonc` naming, and initial deploy with non-interactive flags. `cli/setup/`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.
- **Kernel** · Added `resume deploy` and `resume preview` for production deploys and staged Worker previews. `cli/deploy/`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.
- **Kernel** · Added `resume doctor` for read-only diagnostics across variants, schema contract, `wrangler.jsonc`, Cloudflare auth, Worker presence, and upstream status. `cli/doctor/`, `cli/deploy/wrangler.ts`, `cli/update/index.ts`, `cli/index.ts`, `README.md`, `AGENTS.md`.
- **Kernel** · Added canonical markdown variants in the `docs/markdown-dialect.md` syntax with round-trip serialization, `.md` module loaders, line-and-heading validation errors, and `variant create --markdown`. `lib/resume-markdown.ts`, `lib/resume-content.ts`, `lib/frontmatter.ts`, `lib/markdown-modules.d.ts`, `lib/resume-variants.ts`, `lib/resume-responses.ts`, `app/ResumePage.tsx`, `cli/check/variants.ts`, `cli/variant/`, `cli/contract/generate.ts`, `scripts/text-loader.js`, `next.config.ts`, `bunfig.toml`, `.gitignore`, `docs/markdown-dialect.md`, `docs/schema-contract.md`.

### Changed

- **Kernel** · **Breaking** · Changed `/resume.md` to emit frontmatter and `**organization** · *dateRange*` metadata lines instead of `### title at organization` headings. `lib/resume-markdown.ts`.
- **Surface** · Updated working-copy docs so dialect markdown files edit in place without a mirror. `README.md`, `AGENTS.md`, `CONTEXT.md`, `skills/resume-intake/SKILL.md`.
- **Surface** · Updated deploy docs to lead with `bun run cli preview` and `bun run cli deploy`, add the `workers.dev` subdomain prompt, rank alternative hosts, and cover dashboard fallback. `README.md`.
- **Surface** · Scoped the agent setup prompt to trace claims to the adopter and gate on one-page fit. `README.md`.
- **Surface** · Refined `baseline` typography and spacing to 9.5pt body at 1.55 leading, 25pt name, 12.5pt accented section labels over rules, and added `--t-baseline-accent` and `--t-baseline-rule`. `templates/baseline/index.tsx`, `app/globals.css`, `docs/baseline-craft-pass/`.

### Fixed

- **Kernel** · Replaced Bun-only `import.meta.dir` in `cli/variant/create.ts` with a URL-derived path so `next build` type-checks cleanly. `cli/variant/create.ts`.

### Port

- **Markdown content and `/resume.md`.** Copy `lib/resume-markdown.ts`, `lib/frontmatter.ts`, `lib/resume-content.ts`, `lib/markdown-modules.d.ts`, and `scripts/text-loader.js`, and wire `readResume` and `requireResume` in `app/ResumePage.tsx`, `lib/resume-responses.ts`, and `cli/check/variants.ts`. Add the `[loader]` table in `bunfig.toml`, the `turbopack.rules` `.md` entry in `next.config.ts` while webpack builds use `raw-loader`, `resumes/*.md` in `.gitignore`, and `docs/markdown-dialect.md` matching your section labels. Update any consumer of `/resume.md` for the new frontmatter and meta line format, and drop custom `toMarkdown` template overrides if you want round-trip parsing.
- **Opt-in PDF publishing.** Copy `scripts/` unchanged, verify routes in `scripts/render-pdf.ts`, and follow "Optional: publish the PDF as a file" in `README.md`. Run deploys from an environment with Chrome such as GitHub Actions, and disconnect host Git auto-builds so only the Chrome-equipped workflow deploys.
- **Host configuration.** Keep your existing host config instead of `wrangler.jsonc`, and mirror the UTF-8 headers from `public/_headers` in your host config.
- **CLI and bundled skills.** Copy `cli/`, `skills/`, the `incur` dependency, and the `check`, `cli`, `setup`, `deploy`, and `preview` scripts, plus `.agents/` and `.upstream-reviewed` in `.gitignore`. Keep `cli/variant/` text anchors in `lib/resume-variants.ts` (`import ... from "@/resumes/*.json"`, `} satisfies Record<string, ResumeVariant>;`, `!resumes/default.json`) or update `cli/variant/create.ts` to match yours. Drop `wrangler.jsonc` checks in `cli/doctor/index.ts` if you deploy elsewhere, keep `cli/check/changelog.ts` only if maintaining downstream copies, and rerun `bun run cli contract` after any schema change.
- **Baseline typography.** Copy the point sizes and spacing from `templates/baseline/index.tsx`, and declare `--t-baseline-accent` and `--t-baseline-rule` using `color-mix()` at 40% toward transparent in both screen and `@media print` blocks in `app/globals.css`. The looser 1.55 leading adds roughly 15% vertical height, so check one-page fit under `bun dev`.
- **Dependency installs.** `frozenLockfile = true` in `bunfig.toml` blocks `bun add`, and CLI flags cannot override it, so flip it to `false` during package additions and restore it in the same diff.

## 0.1.0 - 2026-08-09

### Added

- **All layers** · Initial public template release: schema-validated resume JSON rendering a web page, print-ready PDF, JSON endpoint, and Markdown endpoint with the `baseline` template and Mira Sedgewick demo content.

### Port

- **Starting baseline.** Nothing to port. Template copies start from this release.
