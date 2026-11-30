# Resume renderer

Typed content goes in, as JSON or as markdown in a small dialect. A designed resume comes out, as a web page and as a print-ready PDF from the same content. Templates are plain React and Tailwind.

This repo is built for an agent to operate. You edit the content file, the page reloads, you look at it, and you repeat.

It is a GitHub template repository. Press **Use this template**, and the copy is yours. The copy does not depend on this repo at run time, so you can rewrite any part of it. `CONTEXT.md` defines the words this project uses, such as variant, template, and theme.

This is alpha software. Breaking changes are expected, and `CHANGELOG.md` explains each one.

## Features

- **One file, four outputs.** Author in JSON or the Markdown dialect, and publish a responsive web page, US Letter print PDF (browser print or opt-in headless Chrome), validated `/resume.json`, and round-tripping `/resume.md` with `<link rel="alternate">` discovery.
- **JSON, Markdown, or your own editor.** Edit JSON or Markdown in the dialect directly, or let your agent reconcile a working copy in a word processor or cloud doc back into canonical content.
- **Whole-file variants, templates, and themes.** Maintain separate role-tailored resumes at their own URL slugs (`/<slug>`), each bound independently to a React and Tailwind template and CSS-variable theme.
- **Agent-operable CLI, skills, and MCP.** Built on `incur`, the `resume` CLI exposes `--llms`, `--schema`, `--format json`, `skills add` (including the `resume-intake` interview skill), and `mcp add` for local AI clients.
- **Live one-page fit check.** Development mode draws a red dashed rule at the 11-inch boundary with an exact character-overflow count whenever content spills past one letter page.
- **Static export with guided Cloudflare deploy.** `bun run build` outputs plain static files to `out/`. The `resume setup`, `resume preview`, `resume deploy`, and `resume doctor` commands manage Cloudflare Workers end to end, or you can serve `out/` on any static host.
- **Copy-and-own with deliberate upstream updates.** Your copy has no runtime dependency on this repo. The `resume update` command fetches upstream changelog port notes so you or your agent adopt only what you want.

## Run it

Requires [Bun](https://bun.sh) (tested with Bun 1.3.11).

```bash
bun install
bun dev            # http://localhost:3000
bun test
bun run check      # variants, changelog contract, schema contract, and version
```

Edit `resumes/default.json`. The page reloads as you save. If you would rather write markdown, `bun run cli variant create <slug> --markdown` gives you a variant whose content file is `resumes/<slug>.md` in the dialect described in [`docs/markdown-dialect.md`](docs/markdown-dialect.md); it renders the same page.

The content in the repo is a fictional person, Mira Sedgewick. It uses every named section kind. Replace it with your own.

## Hand it to your agent

You do not have to do any of the setup yourself. Paste this to an agent that can run commands, such as Claude Code:

```text
Set up this resume site for me: https://github.com/nweii/resume-renderer

Read AGENTS.md, CONTEXT.md, and lib/schema.ts before you change anything.

1. Ask me where to host it. If I already deploy things somewhere, use that.
   If I don't know, pick Cloudflare for me: this repo ships its config, so it
   is the fewest steps. Tell me I can move to another host later.
2. Replace resumes/default.json with my content. Ask me for a resume, or
   interview me. This step is done when every section I want is filled and
   every claim in the file traces to something I told you. Invent nothing.
   Ask me for a number rather than estimating one.
3. Run `bun dev` and open the page. The layout targets one letter page, and
   a red rule appears when the content runs past it. Cut with me until no
   red rule appears. Tell me what you cut.
4. Put my name in lib/site.ts and in the file names in public/_headers.
5. public/_headers works on Cloudflare and Netlify only. On another host, set
   the same two headers the way that host does it.
6. Deploy. On Cloudflare, run `bun run cli setup` — it handles login, the
   Worker name, and the first deploy, and every prompt is also a flag. My
   browser opens once to approve the host. Relay any prompt it asks. Then
   give me the URL.
7. Add this repo as a remote named upstream, so you can port its later
   changes into my copy. `bun run cli update` then lists only the releases
   newer than the one my copy started from.

Ask me first before anything that spends money or needs my login.
```

The agent needs the repo on disk. Press **Use this template**, clone your copy, then paste the prompt.

## CLI and agent tooling

The `resume` CLI wraps validation, schema contracts, variants, Cloudflare deployment, environment diagnostics, and upstream release review in one interface built on [incur](https://github.com/wevm/incur). Every command works as `bun run cli <command>`, or as `resume <command>` after running `bun link`.

| Command | Purpose |
| --- | --- |
| `resume check` | Validate registered variants, the changelog contract, `docs/schema-contract.md`, and `package.json` version. Pass `--range origin/main..HEAD` to check commits. |
| `resume contract` | Regenerate `docs/schema-contract.md` from `lib/schema.ts`. |
| `resume variant create <slug>` | Scaffold a schema-valid content file (`.json`, or `.md` with `--markdown`), register it in `lib/resume-variants.ts`, and un-ignore it in `.gitignore`. |
| `resume variant list` | List every registered variant with its slug, template, and theme. |
| `resume setup` | Walk through Cloudflare login, Worker naming in `wrangler.jsonc`, and first deploy. Supports `--name`, `--yes`, and `--skip-deploy`. |
| `resume preview` | Build `out/` and run `wrangler versions upload` to stage a preview URL without changing production. |
| `resume deploy` | Build `out/` and run `wrangler deploy` to publish to production. |
| `resume doctor` | Read-only check across variants, `docs/schema-contract.md`, `wrangler.jsonc`, Cloudflare auth, Worker state, and upstream releases. |
| `resume update` | Fetch the `upstream` remote and print changelog sections newer than `.upstream-reviewed`. Pass `--reviewed <tag>` to record a review. |
| `resume skills add` | Install generated command skills and bundled repo skills (such as `resume-intake`) to local coding agents. |
| `resume mcp add` | Register `resume` as a local MCP server. Pass `--agent <name>` to target one client such as `claude-code` or `cursor`, or `--no-global` to install into the repo. |

Agents can inspect the CLI directly without external docs:

- `bun run cli --llms` prints the command manifest (`--llms-full` includes schemas and examples).
- `bun run cli <command> --schema` prints one command's arguments and options as JSON Schema.
- `--format json` makes any command's output machine-readable.

To expose the CLI to your local coding agent as skills or an MCP server, put `resume` on your `PATH` once per machine first:

```bash
bun link                 # `resume` and `bunx resume` now work anywhere
bun run cli skills add   # install command skills and bundled repo skills
bun run cli mcp add      # register the CLI as an MCP server for local clients
```

Without `bun link`, generated skill and MCP configs point to a `resume` command your agent cannot invoke directly. `bun run check` and `bun run cli <command>` work either way without linking.

`skills add` also installs the [`resume-intake`](skills/resume-intake/SKILL.md) skill from `skills/`. Ask your agent to run the resume intake, and it reads `docs/schema-contract.md`, interviews you section by section, asks for missing facts instead of inventing them, and finishes only when `bun run cli check` passes.

Every command operates on the repository at the working directory's git root (`cli/repo.ts`). A downstream copy that removed `cli/` can still run this repository's CLI against itself from its own directory (`bun run <path-to-this-repo>/cli/index.ts doctor`).

## Edit in markdown

You do not have to edit JSON by hand. A variant's content file can be markdown instead, in the dialect described in [`docs/markdown-dialect.md`](docs/markdown-dialect.md): frontmatter for the header, `##` per section, `###` per entry with an organization-and-date line, `-` bullets. The file is canonical content, not a mirror of it. Nothing reconciles it into JSON; the renderer parses it against the same schema, and a problem is reported by line and heading:

```text
resumes/default.md: line 14 (## Experience) — bullets under `## Experience` belong to an entry; add a `### ` heading above them
```

An entry looks like this:

```markdown
### Senior operations designer
**Northline Cooperative** · *2021–Present*

- **Redesigned the order exception workflow** used by 60 branch coordinators, reducing average resolution time from three days to one.
```

You tighten the bullet, save, and the page reloads. The `**bold**` convention is the same in both forms.

To switch an existing variant to markdown, save its `/resume.md` endpoint (or ask your agent for `resumeToMarkdown` of the JSON) as `resumes/<slug>.md`, point the registry entry's import and `resumeFile` at it, and un-ignore it in `.gitignore`. `bun run cli variant create <slug> --markdown` does all of that for a new variant. The dialect reads and writes the same, so `/resume.md` of any variant is a valid content file for it.

## Edit through a working copy

Markdown in the dialect needs no working copy: the file is the content. A working copy is for every other surface — a word processor document, a cloud doc, markdown in some other shape — that you would rather write in. Ask your agent to keep one: a human-friendly mirror of the canonical content, in any format and any editor you like. The agent reconciles whatever you edit back into the canonical content. No special editor or extra application is involved.

The loop has three parts:

1. You edit the working copy in your own editor and save.
2. Your agent watches the file. It validates each change against the schema in `lib/schema.ts` and compiles it into the canonical content — the variant's content file, the only source of truth.
3. `bun dev` is the preview, or the deployed site once you push. The page reloads when the content file changes.

When an edit does not fit the schema, the agent tells you what is wrong instead of writing broken content. The canonical content never leaves a valid state.

To start a working copy, ask the agent to write one from the current content. If you would rather edit in a word processor or a cloud doc, say so — the loop is the same, only the file the agent reads changes.

### Where working copies live

Working copies kept in the repo live in `working/`, one per variant, named by variant slug: `working/default.docx`. The directory is gitignored, because a working copy is always regenerable from the variant's content file — the canonical content is what gets committed. A markdown file in the dialect does not belong there; it belongs in `resumes/`, as the variant's content file.

A working copy can also live outside the repo: a cloud doc, a word processor file in your documents folder. That is fine, but its location gets declared, not remembered. The "Working copies" section in `AGENTS.md` records your chosen surface per variant — format, location, and whether the copy is a persistent mirror or regenerated on demand — so any agent session picks up the same setup. Tell your agent your preference once and it writes the declaration; edit the section by hand whenever you like.

## Check your work

`bun run check` is the one command that says whether the repo is in a good state.

```bash
bun run check                                # the working tree
bun run check --range origin/main..HEAD      # every commit a push would land
```

It checks four things:

1. **Registered variants.** Every variant in `lib/resume-variants.ts` must parse against `lib/schema.ts`. A failure names the file, where in it, and what was wrong, so an agent can fix it without opening a browser. A JSON file is located by path; a markdown file by line and heading:

   ```text
   resumes/default.json: sections.0.bullets.0 — Invalid input: expected string, received number
   resumes/backend.md: line 14 (## Experience) — bullets under `## Experience` belong to an entry; add a `### ` heading above them
   ```

2. **Schema contract freshness.** `docs/schema-contract.md` must match a fresh render from `lib/schema.ts`. Run `bun run cli contract` to regenerate it after schema edits.
3. **Changelog decision.** Any change that touches source files must add an entry under `## Unreleased` in `CHANGELOG.md`, or carry a commit message trailer saying there is nothing to port:

   ```text
   no-changelog: comments only, invisible from a copy of this repo
   ```

   A missing decision fails. An explicit "nothing to port" passes. What matters is that somebody chose, because `CHANGELOG.md` is the only thing a copy of this repo can read to find out what changed. The trailer needs a reason after the colon; a bare `no-changelog:` does not count. `CHANGELOG.md` itself and `.claude/` sit outside the contract. Everything else counts as source, documentation included, because a copy reads the same documentation.

4. **Package version.** `package.json` must carry the version of the newest release heading in `CHANGELOG.md`. `resume --version` reads that field, so a release that forgets to bump it fails here before it is tagged.

## Stay up to date with upstream

A copy created with **Use this template** owns its files and never pulls upstream changes automatically. When you want to review what changed upstream, add this repository once as the `upstream` remote and run `update`:

```bash
git remote add upstream https://github.com/nweii/resume-renderer.git
bun run cli update
```

`update` fetches upstream release tags into `refs/remotes/upstream/tags/*`, separate from your own tags, and prints the `CHANGELOG.md` section and port note of each unreviewed release, oldest first. It never edits files, and being behind upstream exits zero.

After you or your agent port the changes you want (or decide to skip a release), record the newest reviewed tag in the gitignored `.upstream-reviewed` file:

```bash
bun run cli update --reviewed v0.3.0
```

`bun run cli setup` and a first `bun run cli update` automatically seed `.upstream-reviewed` from the newest release heading in your copy's `CHANGELOG.md`, so fresh copies start current. `bun run cli doctor` also reports the unreviewed release count as information.

## Deploy it yourself

The first time, one command covers it:

```bash
bun run cli setup
```

`setup` walks a fresh copy to a live site on a `*.workers.dev` address, in numbered stages with a confirmation before anything touches your Cloudflare account: log in (your browser opens once), name the Worker (it suggests one from the folder name and writes your answer into `wrangler.jsonc`), then build and deploy. It detects what is already done, so rerunning it on a configured copy reports the state and repairs only what is missing — it never duplicates a Worker. Every prompt is also a flag (`--name`, `--yes`, `--skip-deploy`), so an agent can run the whole thing for you: `bun run cli setup --name jane-doe-resume --yes`.

After that, two commands cover everything:

```bash
bun run cli preview       # stage a shareable preview URL; production untouched
bun run cli deploy        # build, then ship to production
```

`deploy` builds and runs `wrangler deploy` against [`wrangler.jsonc`](wrangler.jsonc), which ships for Cloudflare Workers and points [static assets](https://developers.cloudflare.com/workers/static-assets/) at `out/`. The `name` in that file becomes your address; `setup` writes it, or change it by hand. `bun run deploy` is the same command.

`preview` builds and runs `wrangler versions upload`: the version gets its own preview URL to look at or share, and what production serves does not change until you `deploy`. A preview needs an existing Worker to attach to, so the first ever publish is a `deploy`.

When something in the environment is off and you cannot tell what, `bun run cli doctor` diagnoses the whole stitched-together setup — variants, the generated schema contract, `wrangler.jsonc`, Cloudflare authentication, whether the Worker exists, and how far behind upstream the copy is. It changes nothing anywhere; each problem it finds names the fix, network checks skip with a note when offline, and being behind upstream is reported as information, never a failure.

Both commands need only Cloudflare authentication. `wrangler login` opens your browser once, so you can approve the connection; headless, set `CLOUDFLARE_API_TOKEN` to a token with the Workers Scripts: Edit permission instead. An unauthenticated run fails with these same instructions. On your first ever Workers deploy, wrangler also asks you to register a `*.workers.dev` subdomain. Answer it once and you never see it again.

You land on a `*.workers.dev` address, with no DNS and no dashboard.

The site is a static export. `next.config.ts` sets `output: "export"`, so `bun run build` writes plain HTML, CSS, and JavaScript to `out/`. There is no server, so any static host works.

For your own domain, uncomment the `routes` block in `wrangler.jsonc` and deploy again. Cloudflare provisions DNS and the certificate at deploy time. This works when that domain's zone sits on the same Cloudflare account.

If that deploy fails, the zone belongs to another account, or something already serves that hostname. Fix it in the dashboard: open Workers, select your worker, and go to **Domains & Routes**.

On another host, delete `wrangler.jsonc` and point that host at `out/`. Netlify is the closest swap, because it reads `public/_headers` as it is. Vercel and GitHub Pages ignore that file, so reproduce those two headers in that host's own config. Skip that step and your Markdown endpoint loses its UTF-8 charset.

[`public/_headers`](public/_headers) sets the character set and the file name for the data endpoints. Cloudflare and Netlify read this file. On another host, set the same headers the way that host does it. Without them, an en dash in your Markdown endpoint can reach some readers as mojibake.

### Optional: deploy on every push

`bun run cli deploy` from your machine is the shortest path, and nothing here requires CI. [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) is an example for when you want pushes to deploy instead, and it is the practical way to publish a PDF, because its runner comes with Chrome.

It runs manually until you add `CLOUDFLARE_API_TOKEN` (scoped to Workers Scripts: Edit) and `CLOUDFLARE_ACCOUNT_ID` as repository secrets and uncomment the `push` trigger. On another host, swap the final `wrangler deploy` step for that host's deploy command.

**If your host already rebuilds the site when you push, disconnect it from this repo first.** Cloudflare calls this Workers Builds; Netlify and Vercel connect a Git repository. Otherwise both will compete for each deploy. That build cannot print a PDF, because its image has no browser, so it deploys your new page next to a PDF that was never built and the link 404s — while the workflow that did everything right reports success. On Cloudflare, that switch is Workers & Pages → your worker → Settings → Build → disconnect the Git repository.

Keep `name` in `wrangler.jsonc` matching the Worker that serves your domain. Wrangler does not fail on a name with no Worker behind it: it creates that Worker, deploys there, and leaves your domain pointing at the old one, so the live site quietly stops updating.

## Make a PDF

1. Open the page in Chrome.
2. Press `⌘P`.
3. Set **Margins** to **None**, **Scale** to **100**, and turn on **Background graphics**.
4. Save as PDF.

The `@page { size: letter; margin: 0 }` rule in `app/globals.css` sets the page box. If you leave the margins on, Chrome adds its own margins and the layout doubles up.

The PDF link in the site footer opens this print dialog, so a reader can easily do the same.

### Optional: publish the PDF as a file

**Why?** Printing leaves the output up to the reader's browser, which can lead to inconsistent output. Publishing a PDF you rendered yourself gives everyone the same file, at the cost of the setup below.

`bun run pdf` serves `out/`, prints each route using an internal instance of Chrome, and writes `out/<slug>/resume.pdf`. The files land in the gitignored `out/`, so they are rebuilt on each deploy and never committed.

To turn it on:

1. Add `bun run pdf` to the `deploy` script, between the build and the deploy.
2. Point the footer's PDF link at `${prefix}/resume.pdf` in [`app/AgentEndpoints.tsx`](app/AgentEndpoints.tsx), replacing the `window.print()` button. The `"use client"` directive at the top exists only for that click handler, so drop it too. The link will 404 under `bun dev`, where the file has not been built.
3. Deploy from a machine that has Chrome, or from CI. [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml) does the whole thing on a runner that ships Chrome, as "Optional: deploy on every push" above describes.

[`public/_headers`](public/_headers) already names the PDF, so the file downloads with a sensible name once it exists.

## The data model

`resumes/default.json` holds the content. The renderer validates it against the Zod schema in [`lib/schema.ts`](lib/schema.ts). See [`docs/schema-contract.md`](docs/schema-contract.md) for the generated agent-facing summary, and regenerate it with `bun run cli contract`. A schema error gives you a readable page that lists every problem, instead of a half-rendered resume. A markdown content file (`resumes/<slug>.md`, in the dialect of [`docs/markdown-dialect.md`](docs/markdown-dialect.md)) is parsed into this same shape first, and its problems are listed by line and heading.

The top level looks like this:

```ts
{
  header: {
    name,
    subtitle: string[],
    monomark?,
    contact: { email, links?: { url, label }[] }
  },
  sections: Section[]  // discriminated union on `kind`
}
```

There are six section kinds. Four are named, and each one has its own entry shape:

- `skills` — `bullets: string[]`
- `projects` — `entries: { title, dateRange?, bullets }[]`
- `experiences` — `entries: { title, organization?, dateRange?, summary?, bullets }[]`
- `education` — `entries: { title, dateRange?, bullets? }[]`

Two are general, for any section the named kinds do not cover, such as awards or volunteering. Every template renders them.

- `list` — `bullets: string[]`
- `entries` — `entries: { title, organization?, dateRange?, summary?, bullets? }[]`

In a markdown content file, a heading the dialect does not recognize takes one of these two from its structure, so `## Awards` over bullets needs no extra notation.

Every section and entry can carry optional `source` and `derivedFrom` fields. Nothing reads them today. They are a place for a future authoring tool to record where content came from.

### Bold text in bullets

A bullet supports one inline convention. `**text**` renders as bold. The template that renders bullets owns the parser. See `renderRichText` in [`templates/baseline/index.tsx`](templates/baseline/index.tsx). Italics, links, and code are not supported. You can widen the convention in your own template.

```json
"**Redesigned the order exception workflow** used by 60 branch coordinators, reducing average resolution time from three days to one."
```

Read `resumes/default.json` for a worked example of every section kind.

## Make it yours

There are four knobs. The rest is framework.

1. **Your content.** Rewrite `resumes/default.json`, or register a markdown file in its place. The exact shape is in `lib/schema.ts`; the markdown notation for it is in `docs/markdown-dialect.md`.
2. **Your identity.** [`lib/site.ts`](lib/site.ts) holds the name, title, description, and favicon colors. Replace `app/favicon-mark.svg` with your own mark. Copy the name into the file names in [`public/_headers`](public/_headers), so a saved file gets a name you recognize.
3. **Your colors.** Each variant names a `themeId` in [`lib/resume-variants.ts`](lib/resume-variants.ts). The page root then gets `data-resume-theme="<id>"`. Add a block with that id in [`app/globals.css`](app/globals.css) and declare CSS custom properties in it. Templates read those properties, so a theme restyles a template without changing it. Two routes can share one template and use different themes.
4. **Your font.** The baseline template reads one property, `--t-baseline-font`. For a system font or a self-hosted font, edit that value in `app/globals.css`. For a Google Font, load it with `next/font/google` in your own `lib/fonts.ts`. Put its CSS variable on `<html>` in `app/layout.tsx`, then point `--t-baseline-font` at that variable. `next/font` copies the font files into the build, so the live page makes no request to Google.

Past these knobs it is ordinary React and Tailwind. Section headers, the grid, print-only elements: all of it is component work in `templates/` and `app/globals.css`. [`app/page.tsx`](app/page.tsx) and [`app/[variant]/page.tsx`](app/[variant]/page.tsx) stay thin. They look up a variant in [`lib/resume-variants.ts`](lib/resume-variants.ts), read its content through [`lib/resume-content.ts`](lib/resume-content.ts) (which parses markdown and validates either format), and render the template that the variant names.

### Templates

- **`templates/<id>/`** is one folder per layout. It exports `shell` for the outer layout classes and `Document` for the resume body.
- **`templates/index.ts`** maps template ids to those exports. Add a folder, register it here, then point a variant's `templateId` at the new id.

This repo ships one template, `baseline`. It is a plain single-column resume at letter size. It is meant to be read, understood, and replaced. The conventional look is on purpose: a plain template is easier to make your own than an opinionated one.

The agent feedback toolbar (`Agentation` in `app/layout.tsx`) runs in development only. Delete it if you do not want it.

### Variant paths

[`lib/resume-variants.ts`](lib/resume-variants.ts) is the one place that defines public paths. Each entry binds one URL slug to a content file (`.json`, or `.md` in the dialect), a template id, and a theme id.

- `/` renders the default variant.
- `/default` renders the same content through the path-based mechanism.

To add a route, copy the `default` entry. Point `resume` at another imported content file and `resumeFile` at its path; a `.md` import is the file's text (the `[loader]` table in `bunfig.toml` and the `*.md` rule in `next.config.ts` make it so). Then change `slug` and `pathname`, and change `templateId` or `themeId` if you want. The static export finds it through `generateStaticParams()`.

## Add a section kind

A section that fits a bullet list or a list of entries already renders as `list` or `entries`. Add a named kind when a template should treat that section differently.

All templates and the markdown dialect share the schema. Each one must handle every kind you add. The discriminated union keeps them in step.

1. Add a section variant to the `sectionSchema` union in **`lib/schema.ts`**. Give it a unique `kind` value and its entry shape.
2. Add a `case` to the `Document` switch in each template listed in **[`templates/index.ts`](templates/index.ts)**. Add the section styling that the layout needs.
3. If your themes use per-section properties, declare them in **`app/globals.css`**. Add them to each `[data-resume-theme="…"]` block, and to the block inside `@media print`.
4. Add the labels that name the kind to `sectionKindLabels` in **`lib/resume-markdown.ts`**. The dialect reads the rest from the schema: a kind built from the existing fields (`title`, `organization`, `dateRange`, `summary`, `bullets`) needs nothing more. A new field needs a notation, in both `resumeToMarkdown` and the parser, and a line in `docs/markdown-dialect.md`.
5. Run `bun run cli contract` and commit `docs/schema-contract.md`.

TypeScript reports any switch arm or label row you miss, because it checks the union for completeness.

## Data endpoints

Each variant publishes three representations, and a fourth if you turn the PDF on. An agent or a script can read the resume without parsing HTML.

| URL                                    | Format   | Notes                                                                 |
| -------------------------------------- | -------- | --------------------------------------------------------------------- |
| `/` · `/<slug>`                        | HTML     | The rendered template.                                                |
| `/resume.json` · `/<slug>/resume.json` | JSON     | Validated data, pretty-printed. Parse it against `lib/schema.ts`.     |
| `/resume.md` · `/<slug>/resume.md`     | Markdown | The dialect in `docs/markdown-dialect.md`; a valid content file as-is. |
| `/resume.pdf` · `/<slug>/resume.pdf`   | PDF      | US letter. Opt-in — see "Make a PDF".                                 |

The markdown writer in [`lib/resume-markdown.ts`](lib/resume-markdown.ts) reads the schema, so a new template gets Markdown without new code, and its output parses back into the same content. A template can export its own `toMarkdown` in [`templates/index.ts`](templates/index.ts) when its outline is different; an override leaves the dialect, so its output no longer round-trips. The `**bold**` convention is already valid Markdown and passes through unchanged.

`next build` writes the first three as static files, and `bun run pdf` adds the fourth when you enable it. They serve straight from the CDN, and nothing runs on a server.

The HTML page points at its siblings in two ways. The head carries `<link rel="alternate">` tags for JSON and Markdown, through Next's `metadata.alternates.types`. A small "JSON · Markdown · PDF" footer sits under the resume, where the PDF entry opens the print dialog until you publish a PDF file. The first is the path that crawlers and agents follow. The second tells a human reader that the page is published in more than one form.

## Variants

A variant is one whole content file. It is bound to a template and a theme, at its own URL.

`bun run cli variant create <slug>` does the whole registration in one step: it writes a schema-valid placeholder file to `resumes/<slug>.json` (or `resumes/<slug>.md` in the markdown dialect, with `--markdown`), adds the registry entry in `lib/resume-variants.ts` (pass `--template` to bind a template other than `baseline`; the theme defaults to the template's id, and `--theme` picks another), and adds the `.gitignore` un-ignore line, so the new route builds immediately. Replace the placeholder content, then run `bun run check`. `bun run cli variant list` prints every registered variant with its slug, template, and theme.

Deleting a variant is manual for now: reverse the three edits `create` makes. Delete the content file, remove the entry and its import from `lib/resume-variants.ts`, and remove its `!resumes/<slug>.…` line from `.gitignore`. Delete its working copy too, if one exists. `bun run check` confirms nothing dangles.

Files for a specific role, such as `backend-staff.json` or `backend-staff.md`, stay untracked. The `resumes/*.json` and `resumes/*.md` rules in `.gitignore` keep drafts off the record. When you register one in `lib/resume-variants.ts`, add a matching un-ignore line and commit the file. The build imports every registered variant, so a fresh clone cannot render without it.

A variant is not a filtered view of the default. Each one is a whole file, tuned by hand. The duplication is on purpose. It lets you cut, reorder, and re-emphasize for one role, and no other variant changes.

## Page fit

The shipped layout targets one page at 8.5 × 11 inches. US letter is the only page geometry today.

In `bun dev`, `app/PageEdge.tsx` measures the article each time it renders. If the content passes the 11-inch boundary, it draws a red dashed rule there and reports how much text sits below it. When the content fits, nothing appears. The production build drops the indicator.

If the content does pass the boundary, Chrome breaks it across two pages. The `print:break-inside-avoid` rule on entry wrappers keeps one entry from splitting across the break.

Verify one-page fit visually in the browser under `bun dev` or in the exported PDF. `bun test` validates schema structure and serialization, not rendered page height.

## Project docs

- [`AGENTS.md`](AGENTS.md) — how an agent works in this repo, including the kernel and adopter-surface test and working-copy conventions.
- [`CONTEXT.md`](CONTEXT.md) — the words this project uses.
- [`VISION.md`](VISION.md) — tenets that guide open design and maintenance decisions.
- [`CHANGELOG.md`](CHANGELOG.md) — what changed in each release, written for an agent that ports a change into a copy.
- [`docs/schema-contract.md`](docs/schema-contract.md) — generated schema contract read by agents before writing content.
- [`docs/markdown-dialect.md`](docs/markdown-dialect.md) — markdown notation for content files and `/resume.md`.

## Stack

Next.js 16 (App Router, static export), React 19, Tailwind v4, Zod 4, and Bun as the run time and package manager.

## License

MIT. See `LICENSE`.
