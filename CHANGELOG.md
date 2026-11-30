# Changelog

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.0.0/), with two additions for the reader this file is written for: an agent porting a change into a downstream copy that has already diverged.

- Every entry is tagged **kernel** or **surface**, and says whether it breaks. Kernel is the schema contract, the template registry interface, the print pipeline, and the representation endpoints — parts other parts trust. Surface is templates, section-kind vocabulary, themes, content, and conventions — parts you are expected to rewrite. Demo content is its own layer and never breaks a downstream.
- Each release ends with **Port**, addressed to that agent. The entries say what changed; the port note says how to carry it across.

Versions are 0.x semver read as severity, not compatibility: a minor bump means at least one breaking kernel change, a patch means everything in the release is additive or surface-only.

## Unreleased

### Changed

- **Surface** · Not breaking · Expanded the README with a feature overview, full CLI command reference, upstream update guide, MCP discovery (`mcp add`), missing doc links, and the corrected header contact shape. `README.md`.

### Security

- **Surface** · Not breaking · Next.js and `eslint-config-next` 16.2.4 → 16.4.2, which pulls `sharp` 0.35.5, past the October 2026 Next.js advisories (`use cache` RCE, SVG-through-`sharp` RCE CVE-2026-96889, Server Actions DoS). `package.json`, `bun.lock`.
- **Surface** · Not breaking · Next.js and `eslint-config-next` 16.4.2 → 16.4.6, past the November 2026 Next.js advisories (Cache Components cross-tenant disclosure GHSA-mfr8-8qww-v76h and six medium-severity fixes). `package.json`, `bun.lock`.

### Fixed

- **Surface** · Not breaking · `@types/bun` is a dev dependency, so `next build`'s type check resolves `bun:test` in test files; the CLI test helper's `json()` returns `unknown`. `package.json`, `bun.lock`, `cli/repo.test.ts`.

### Port

A static export runs no Next.js server, so none of the advisories is reachable on a deployed copy; the bump is hygiene for any copy that adds a server runtime. Run `bun add next@16.4.6` and `bun add -d eslint-config-next@16.4.6 @types/bun` (flip `frozenLockfile` off for the install, as AGENTS.md describes). If `next build` then fails its type check on a test file, add `@types/bun` if you skipped it, and type any test helper that parses CLI JSON as `unknown`.

## 0.3.0 — 2026-09-23

### Added

- **Kernel** · Breaking · Two general section kinds, `list` (a label plus bullets) and `entries` (a label plus entries with title, and optional organization, dateRange, summary, bullets), so a section the named kinds do not cover renders under its own label. Every template must handle both. `lib/schema.ts`, `templates/baseline/index.tsx`, `docs/schema-contract.md`, `README.md`, `CONTEXT.md`, `AGENTS.md`.
- **Kernel** · Not breaking · In markdown, a `## ` label outside `sectionKindLabels` takes its kind from structure (any `### ` entry makes it `entries`, bullets alone make it `list`) instead of failing; an explicit marker and a known label resolve as before. The writer marks a general-kind section only when structure alone would read it back as another kind. `lib/resume-markdown.ts`, `docs/markdown-dialect.md`, `cli/contract/generate.ts`, `skills/resume-intake/SKILL.md`.

### Fixed

- **Surface** · Not breaking · The `organization` field's description states what the field holds instead of how one template renders it. `lib/schema.ts`, `docs/schema-contract.md`.

### Port

Content is unaffected: every existing JSON and markdown file validates and renders as before. The work is in your templates, which dispatch exhaustively over section kinds and will fail to type-check until they handle both new kinds.

Copy `listSection`, `generalEntry`, `entriesSection`, and the shared `organization` field from `lib/schema.ts`, and add the two sections to your `sectionSchema` union. Then give each template in `templates/index.ts` two handlers. The smallest port stacks each new kind onto the named kind with the same shape, as `templates/baseline/index.tsx` does:

```tsx
case "skills":
case "list":
  return (
    <SectionShell key={key} label={section.label}>
      <BulletList bullets={section.bullets} />
    </SectionShell>
  );
// …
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

An `entries` entry may carry every entry field, and its `bullets` are optional, so its handler must render an organization, a summary, and an entry with no bullets. If your experiences handler assumes bullets are present, guard it.

For markdown, copy `lib/resume-markdown.ts` whole if yours has not diverged. If it has, the change is local: add `list: []` and `entries: []` rows to `sectionKindLabels`, add `structuralKinds` and `impliedKind`, call `impliedKind` in `renderSection` and in the parser's `openSection` (with `sectionHasEntry`, which looks ahead for a `### ` heading), and delete the parser's `unresolved` field and `settleLabel`. If your copy renamed the general kinds, change the two strings in `structuralKinds`. Copy the "Sections: `##`" part of `docs/markdown-dialect.md`, keeping your own label table. Run `bun run cli contract` and commit `docs/schema-contract.md`.

## 0.2.1 — 2026-09-07

### Added

- **Kernel** · Not breaking · `check` fails when `package.json`'s `version` lags the newest release heading in `CHANGELOG.md`, and `resume --version` reads `package.json`, the one place the version lives; `package.json` now says 0.2.0 to match the tag. `cli/check/version.ts`, `cli/check/index.ts`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.
- **Kernel** · Not breaking · `variant create --theme <id>`; without it the theme is the template's id instead of always `baseline`. `--template` is validated at run time against the registered templates. `variant list` prints the theme. `cli/variant/create.ts`, `cli/variant/index.ts`, `README.md`, `AGENTS.md`.

### Changed

- **Kernel** · Not breaking · `update` returns each release's changelog section once, in `releases[].section`; the message carries only the summary line (with the tags) and the closing instruction. Output for two releases halves. `cli/update/index.ts`.
- **Kernel** · Not breaking · `update` and `doctor` fetch upstream's tags into `refs/remotes/upstream/tags/*` (`git fetch --no-tags upstream '+refs/tags/*:refs/remotes/upstream/tags/*'`) and read release changelogs from those refs, instead of importing upstream's tags into the copy's own `refs/tags/*` and listing everything there. A copy's own version-shaped tags no longer read as upstream releases, a tag named like an upstream release no longer makes the fetch fail, and `git push --tags` from a copy never publishes upstream's tags. `doctor` reads the same `reviewUpstream()` the command does. `cli/update/index.ts`, `cli/doctor/index.ts`.
- **Kernel** · Not breaking · A fresh copy starts current with upstream. `setup` seeds `.upstream-reviewed` with the release the copy was created from, read from the newest release heading in the copy's own `CHANGELOG.md`, and a first `update` on a copy without a marker seeds it the same way; `doctor` reads the same starting point without writing. The first review no longer lists the release the copy already has. `doctor` and `update` now say "never reviewed" in the same words. `cli/update/index.ts`, `cli/setup/index.ts`, `cli/doctor/index.ts`, `README.md`, `AGENTS.md`, `.gitignore`.
- **Kernel** · Not breaking · Every command reads the repo at the working directory's git root instead of the checkout the CLI was loaded from: `check`, `doctor`, `contract`, and `variant` load that repo's registry, schema, content reader, and template registry through `cli/repo.ts`; `setup`, `deploy`, and `preview` read files and run wrangler there; `check` reads a markdown variant's file from disk. `cli/repo.ts`, `cli/check/`, `cli/contract/`, `cli/doctor/index.ts`, `cli/deploy/wrangler.ts`, `cli/setup/index.ts`, `cli/variant/`, `README.md`, `AGENTS.md`.
- **Surface** · Not breaking · The markdown parser accepts `—`, `-`, `|`, and `,` as well as `·` between `**organization**` and `*dateRange*` on an entry's meta line, surrounding spaces optional, so a hand-written file from another markdown resume convention parses without edits. The writer still emits `·`. `lib/resume-markdown.ts`, `docs/markdown-dialect.md`.

### Port

If your copy took the CLI, copy `cli/update/index.ts` whole and re-apply the one-line `reviewUpstream()` call in `cli/doctor/index.ts`'s upstream finding, then the `seedMarker` call in `cli/setup/index.ts`'s detect stage. After porting, delete any upstream tags the old fetch imported into your copy (`git tag -d v0.1.0 v0.2.0`, or whichever names match upstream's releases); they are dead weight and `git push --tags` would publish them. Your `.upstream-reviewed` is unaffected: if it exists it stays authoritative, and if it does not, the next `update` seeds it from the newest release heading in your `CHANGELOG.md`, which is right only if that heading is still upstream's release. If your copy has cut releases of its own, seed it by hand with `bun run cli update --reviewed <tag>` before running `update`. No content, template, or schema change here.

Repo-root resolution is `cli/repo.ts` plus the call sites: copy the file, then replace every `import.meta`-relative path and every bare relative read in your `cli/` with `repoPath(...)`, every `spawnSync` of git, bun, or wrangler with one that passes `cwd: repoRoot()`, and every static `@/lib/...` or `@/templates` value import in a command with `loadRepoModule(...)` as `cli/check/variants.ts`, `cli/contract/generate.ts`, and `cli/variant/create.ts` do here (type-only imports can stay). Those loads expect `lib/resume-variants.ts`, `lib/resume-content.ts`, `lib/schema.ts`, `lib/resume-markdown.ts`, and `templates/index.ts` at those paths; if yours moved, change the strings. Bun resolves a loaded module's `@/` imports through the module's own nearest `tsconfig.json`, so a copy's alias keeps working when this repo's CLI runs inside it. `bunfig.toml`'s `[loader]` table is read from the working directory, which is why `check` reads a markdown file from disk rather than trusting the registry import. The commands that made this necessary are `doctor` and `check` run out-of-tree, where they used to validate the CLI's own checkout and report it as the copy's; `cli/repo.test.ts` is the guard, and it needs only `git` and this checkout's `node_modules`.

The version check is `cli/check/version.ts`, wired into `check` like the contract check. Add "set `version` in `package.json`" to your release steps beside the changelog heading, and replace the version literal in `cli/index.ts` with `pkg.version` from `import pkg from "../package.json"`. A copy with no versioned `## X.Y.Z` heading in its changelog passes the check vacuously.

For the theme, `addVariantToRegistry` takes a fifth `themeId` parameter that defaults to the template id, and `variant create` gains `--theme`, falling back to `--template` in `cli/variant/index.ts`. If your themes are not named after their templates (a `playroom` template whose theme is `playroom-dark`, say), change that fallback or pass `--theme`. The `--template` option is a plain string validated against the target repo's `templates/index.ts` at run time, so the enum built from a static import is gone.

## 0.2.0 — 2026-09-07

### Added

- **Surface** · Not breaking · Docs only: `VISION.md` states the core idea and the three tenets that govern judgment calls; AGENTS.md points agents at it. `VISION.md`, `AGENTS.md`.
- **Kernel** · Not breaking · An opt-in PDF representation. `bun run pdf` prints every route with headless Chrome into the gitignored `out/`. Nothing calls it by default. `scripts/print-pdf.ts`, `scripts/render-pdf.ts`, `package.json`, `public/_headers`.
- **Surface** · Not breaking · A deploy workflow that builds, prints the PDFs, and runs `wrangler deploy`. Manual until an adopter adds two Cloudflare secrets and uncomments the `push` trigger. `.github/workflows/deploy.yml`.
- **Surface** · Not breaking · `wrangler.jsonc`, the restored `deploy` script, and a setup prompt an adopter hands to their own agent. `wrangler.jsonc`, `package.json`, `README.md`, `AGENTS.md`.

- **Surface** · Not breaking · Docs only: the working-copy editing loop — edit any human-friendly mirror, the agent validates and compiles it into canonical content, `bun dev` previews. `README.md`.
- **Surface** · Not breaking · The working-copy convention: a gitignored `working/` home (one copy per variant, named by slug), a user-editable declaration table in AGENTS.md recording each variant's surface, and agent-facing lifecycle rules — canonical wins on conflict, copies stay regenerable, stale copies get cleaned up. `.gitignore`, `AGENTS.md`, `README.md`.
- **Kernel** · Not breaking · A `resume` CLI on [incur](https://github.com/wevm/incur), with `check` as its first command: every registered variant must parse against the schema. `cli/`, `package.json`, `bun.lock`, `README.md`, `AGENTS.md`.
- **Kernel** · Not breaking · `docs/schema-contract.md`, the agent-facing content contract generated from the Zod schema by `bun run cli contract`. `check` fails while it is stale, so the document agents read and the validator cannot drift apart. `cli/contract/`, `cli/check/contract.ts`, `cli/check/index.ts`, `cli/index.ts`, `docs/schema-contract.md`, `AGENTS.md`.
- **Surface** · Not breaking · `.describe()` prose on the section-kind discriminators and the fields whose meaning is not obvious from the type; the generated contract carries it. `lib/schema.ts`.
- **Kernel** · Not breaking · `update`, the CLI command for a downstream copy: fetch the `upstream` remote, compare its tagged releases against the last-reviewed marker, and print each unreviewed release's changelog section oldest-first for the operating agent to judge and port. It never applies anything, and being behind is never an error. `--reviewed <tag>` records the review in `.upstream-reviewed`, a gitignored per-copy dotfile. `cli/update/`, `cli/index.ts`, `.gitignore`, `AGENTS.md`.
- **Kernel** · Not breaking · A `variant` command group: `variant create <slug>` scaffolds a schema-valid content file, registers it in the variant registry and `.gitignore`, and yields a rendering route; `variant list` reads the registry back. Deletion stays manual and is documented. `cli/variant/`, `cli/index.ts`, `README.md`, `AGENTS.md`.
- **Surface** · Not breaking · `skills/resume-intake/`, the first bundled agent skill: an interview-driven intake that turns a user's material into schema-valid variant content, loading `docs/schema-contract.md` for the shape and finishing only when `check` passes. `skills add` installs it alongside the generated command skills. `skills/resume-intake/SKILL.md`, `cli/index.ts`, `.gitignore`, `README.md`, `AGENTS.md`.
- **Surface** · Not breaking · `check` also enforces the changelog contract — a source-touching change needs an entry under `## Unreleased` or a `no-changelog: <reason>` commit trailer. `cli/check/changelog.ts`, `README.md`, `AGENTS.md`.

- **Kernel** · Not breaking · `setup`, the guided first run from a fresh template copy to a live workers.dev URL. It detects state (auth, Worker name, existing deploy), runs only the missing stages behind confirmation gates — Cloudflare login, writing the Worker name into `wrangler.jsonc` by text anchor, and the first deploy through the same path as `deploy` — and is idempotent: rerunning reports state and repairs what is missing. Every prompt has a flag (`--name`, `--yes`, `--skip-deploy`) for agent-driven use. The custom domain stays out of setup; it remains the documented config edit. `cli/setup/`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.
- **Kernel** · Not breaking · `deploy` and `preview`, the CLI's publishing commands. `deploy` builds the static export and runs `wrangler deploy` — the explicit production deploy. `preview` builds and runs `wrangler versions upload`, printing the staged version's preview URL while production stays as it was. Both work from a fresh copy given only Cloudflare authentication; an unauthenticated run fails naming the fix (`bunx wrangler login`, or `CLOUDFLARE_API_TOKEN` with Workers Scripts: Edit). The `deploy` npm script now routes through the CLI, and a `preview` script joins it. `cli/deploy/`, `cli/index.ts`, `package.json`, `README.md`, `AGENTS.md`.

- **Kernel** · Not breaking · `doctor`, the CLI's diagnostic command. It checks the stitched-together environment — every variant against the schema, the generated contract's freshness, `wrangler.jsonc`'s validity, Cloudflare auth, whether the configured Worker exists, and upstream staleness — and reports one finding per check, each problem naming its fix. It is read-only everywhere, network checks skip with a note when unreachable, and being behind upstream is information, never a failure: a healthy or merely behind copy exits zero. The auth classifier also learned wrangler's malformed-token error codes (6003, 6103, 6111). `cli/doctor/`, `cli/deploy/wrangler.ts`, `cli/update/index.ts`, `cli/index.ts`, `README.md`, `AGENTS.md`.

- **Kernel** · Not breaking · Markdown as a content format. A variant's content file may be `resumes/<slug>.md` in a small dialect (`docs/markdown-dialect.md`): frontmatter for the header, `##` per section with the kind read from the label or a `<!-- kind: x -->` marker, `###` per entry with an `**organization** · *dateRange*` line, `-` bullets. `parseResumeMarkdown` in `lib/resume-markdown.ts` is the deterministic inverse of `resumeToMarkdown` (parse(toMarkdown(content)) equals content, tested on the demo content), and both read the schema for what each kind holds. `lib/resume-content.ts` reads either format into validated content or into issues stated in the file's terms (JSON path, or line and heading); the page, the data endpoints, and `check` go through it. `.md` imports are text, via `bunfig.toml`, `next.config.ts` with `scripts/text-loader.js`, and `lib/markdown-modules.d.ts`. `variant create --markdown` scaffolds a markdown variant. `lib/resume-markdown.ts`, `lib/resume-content.ts`, `lib/frontmatter.ts`, `lib/markdown-modules.d.ts`, `lib/resume-variants.ts`, `lib/resume-responses.ts`, `app/ResumePage.tsx`, `cli/check/variants.ts`, `cli/variant/`, `cli/contract/generate.ts`, `scripts/text-loader.js`, `next.config.ts`, `bunfig.toml`, `.gitignore`, `docs/markdown-dialect.md`, `docs/schema-contract.md`.

### Changed

- **Kernel** · Breaking · The `.md` representation is now the dialect: it opens with a frontmatter block, and an entry's organization and date sit on the line under its `###` heading as `**organization** · *dateRange*` instead of `### title at organization` and a separate `*dateRange*` line. Anything that parsed the old outline needs the new one. `lib/resume-markdown.ts`.
- **Surface** · Not breaking · Working-copy docs: markdown in the dialect is canonical content, edited in place with no reconciliation; a working copy is for other surfaces. The declared-surfaces table no longer defaults to a markdown mirror. `README.md`, `AGENTS.md`, `CONTEXT.md`, `skills/resume-intake/SKILL.md`.
- **Surface** · Not breaking · The README deploy section leads with `bun run cli preview` and `bun run cli deploy` instead of the raw wrangler invocation. `README.md`.
- **Surface** · Not breaking · The setup prompt now bounds its content step (every claim traces to the adopter, nothing invented), gates on the one-page fit, and handles an adopter with no host in mind. `README.md`.
- **Surface** · Not breaking · Deploy docs cover the one-time `workers.dev` subdomain prompt, rank the host alternatives by how much config each needs, and keep the dashboard as the fallback when a custom-domain deploy fails. `README.md`.
- **Surface** · Not breaking · The baseline template's type and rhythm: body 9.5pt at 1.55 leading (was 9pt at 1.3), name 25pt, section labels 12.5pt in a new accent color over a faded rule, entry titles 11pt, page margins 0.5in top and 0.7in sides. Two new theme tokens, `--t-baseline-accent` and `--t-baseline-rule`, carry the accent; before and after renders are in `docs/baseline-craft-pass/`. `templates/baseline/index.tsx`, `app/globals.css`, `docs/baseline-craft-pass/`.

### Fixed

- **Kernel** · Not breaking · `next build`'s TypeScript pass fails on a fresh copy: `cli/variant/create.ts` used the Bun-only `import.meta.dir`, which that pass rejects; a warm incremental cache hid it. Replaced with a URL-derived path. `cli/variant/create.ts`.

### Port

Markdown content is one module and its plumbing. Copy `lib/resume-markdown.ts` whole (it replaces your Markdown converter; if you added a section kind, add its labels to `sectionKindLabels` and, only if the kind has a field outside title/organization/dateRange/summary/bullets, a notation for it in both `renderEntry` and the parser), plus `lib/frontmatter.ts`, `lib/resume-content.ts`, and `lib/markdown-modules.d.ts`. Route the three readers through `readResume`/`requireResume` as `app/ResumePage.tsx`, `lib/resume-responses.ts`, and `cli/check/variants.ts` do here. Add the `[loader]` table to `bunfig.toml`, the `turbopack.rules` entry to `next.config.ts` with `scripts/text-loader.js` beside it (Turbopack's built-in `raw` module type exports nothing usable as of Next 16.2, hence the four-line loader; a webpack build needs the equivalent `raw-loader` rule instead), and `resumes/*.md` to `.gitignore`. `cli/variant/create.ts` gains a format parameter; port it if you took the CLI. Then regenerate the contract so its intro links the dialect page, and copy `docs/markdown-dialect.md`, editing its label table to match yours.

The breaking part is only the `.md` endpoint's shape. If nothing of yours reads `/resume.md`, there is nothing to migrate; the demo content is unchanged because JSON stays as it was. If a template of yours overrides `toMarkdown`, its output is outside the dialect and does not round-trip; either drop the override or accept that markdown files for that template are hand-written.

Nothing else to port unless you want to publish a PDF. If you do, copy `scripts/` as it is — `print-pdf.ts` has no resume knowledge and needs no adaptation. In `render-pdf.ts`, check the route-to-file mapping against your variants and the expected page size against your `@page` rule. Then follow "Optional: publish the PDF as a file" in the README.

Chrome must exist wherever you deploy from, so a host that rebuilds on push usually cannot do this — its image has no browser. Disconnect that build before enabling the workflow, or both deploy the same push and the one without a PDF can land last, while the workflow reports success. This happened in practice, not in theory.

For the host config: if your copy already has its own, keep it and delete `wrangler.jsonc`. Off Cloudflare, translate the headers in `public/_headers` to that host's mechanism, or your Markdown endpoint loses its UTF-8 charset.

The CLI is new and nothing else calls it, so take it or leave it. To take it, copy `cli/`, the `incur` dependency, and the `check` and `cli` scripts. The bundled skill travels with it: copy `skills/` and the `include` line in `cli/index.ts`, add `.agents/` to your `.gitignore`, and rerun `skills add`. The skill reads your generated `docs/schema-contract.md`, so it needs no adaptation however far your schema has diverged. `cli/check/variants.ts` reads your registry and your schema through the same two modules this repo uses, so it needs no adaptation however far your content has diverged. `cli/doctor/` reads everything through those same modules plus `wrangler.jsonc`, so on Cloudflare it ports as-is; if your copy deleted `wrangler.jsonc` for another host, drop the config, auth, and Worker checks from `cli/doctor/index.ts` or they will call that deletion a problem.

`cli/variant/` edits `lib/resume-variants.ts` and `.gitignore` by text anchors: the last `import ... from "@/resumes/*.json"` line, the closing `} satisfies Record<string, ResumeVariant>;` line, and the `!resumes/default.json` line. If your copies keep those shapes, it ports as-is; if they diverged, update the anchors in `cli/variant/create.ts` — the command refuses to edit a file it does not recognize, so a mismatch fails loudly rather than corrupting the registry.

The contract generator (`cli/contract/`) reads your schema through `lib/schema.ts` like everything else, so it needs no adaptation. After porting any schema change, run `bun run cli contract` and commit `docs/schema-contract.md`, or `check` will name it stale.

`cli/check/changelog.ts` is the part that assumes things about you. Keep it only if your copy still keeps a `CHANGELOG.md` with an `## Unreleased` section, and it is worth keeping only if your copy has downstreams of its own. Its one tunable is `OUTSIDE_CONTRACT`, the paths that never reach a copy. Widen that list rather than loosening the rule: a check that lets silence pass stops being a check.

The baseline template change is a set of numbers, so port it by value rather than by diff: the template's class strings name every size and spacing in points, and the comment above `shell` in `templates/baseline/index.tsx` summarizes the scale. Your theme block needs the two new tokens or the section labels, bullet markers, and contact links render in the fallback color: add `--t-baseline-accent` and `--t-baseline-rule` to both the screen and `@media print` blocks in `app/globals.css` (or whatever namespace your theme uses). The rule is `color-mix()` of the accent at 40% toward transparent; set the accent to your heading color for an all-black document. After porting, open `/` under `bun dev` and confirm your own content still fits one page — the looser leading adds roughly 15% height, and the overflow ruler tells you the moment it spills.

`cli/update/` is written for you, the downstream. It needs the `upstream` remote from the README's setup steps and nothing else; copy it with the rest of `cli/` and add `.upstream-reviewed` to your `.gitignore`. If your copy has no downstreams of its own, the command still earns its keep — it is how you review these very port notes.

Adding `incur` is the first dependency this repo has taken since it was published, which surfaced a trap now written down under "Installs" in `AGENTS.md` — `frozenLockfile = true` blocks `bun add`, and no flag overrides it.

## 0.1.0 — 2026-08-09

### Added

- **All layers** · Not breaking · The repo as published: schema-validated resume JSON rendering to a web page, a print-ready PDF, and Markdown and JSON endpoints, with the `baseline` template and the Mira Sedgewick demo content.

### Port

Nothing to port. This is the starting point a downstream copies from.
