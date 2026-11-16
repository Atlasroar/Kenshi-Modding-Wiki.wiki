# Contributing

Help improve a guide, contribute a tested modding workflow, fix navigation, or
make the site easier to read. Small, focused pull requests are welcome.

## Choose a starting point

- Choose the appropriate [issue form](https://github.com/Atlasroar/Kenshi-Modding-Wiki/issues/new/choose):
  Site error, New page submission or request, Media submission, Correction,
  or Feature or site improvement. Include the affected page and relevant
  evidence. Drafts and media need source and reuse-rights information.
- Use [Discussions](https://github.com/Atlasroar/Kenshi-Modding-Wiki/discussions)
  for general modding questions. Blank issues remain available when no form fits.
- Follow [[Writing Guides|Writing-Guides]] for a new article,
  including its copyable starter.
- Follow [[CSS and Theme|CSS-and-Theme]] for visual changes.

Website editing happens through Markdown and GitHub, not through an account on
the public guide website. You do not need Obsidian or access to the original vault.
Website-maintainer knowledge belongs in this GitHub Wiki.

## Make a small change

1. Fork the repository and create a branch, or use a branch in this repository
   if you have write access. GitHub's file editor is sufficient for a small
   text correction; select the option to propose a change in a pull request.
2. Edit the appropriate Markdown under `content/`. Keep existing guide paths
   stable and use folder-qualified links.
3. Keep source credits, license notices, warnings, and uncertainty intact.
   Clearly separate newly verified corrections from the original source.
4. Open a pull request describing the outcome, evidence, and any limitations.
   Site checks run automatically. A maintainer reviews publication before merge.

Do not commit private notes, credentials, personal vault paths, or unrelated
attachments, even with `publish: false`. Repository history is public.

## Local preview

Install Node.js 24, then run:

```shell
npm ci
npm run dev
```

Before submitting:

```shell
npm run format
npm run check
npm run build
npm run test:site
```

The generated-site checks need a fresh production build. Do not commit `public/`,
`node_modules/`, or generated caches. The normal dev server uses the site root;
production checks use the repository subpath.

## Content and media boundaries

New text and media need a clear source and appropriate permission. Do not assume
the repository's GPL license or Quartz's MIT license covers third-party guides
or screenshots; see [third-party notices](https://github.com/Atlasroar/Kenshi-Modding-Wiki/blob/main/THIRD_PARTY.md).

The initial release deliberately retains 46 image placeholders. Do not remove
them, fetch expired signed URLs, or import the entire reference collection as
part of an unrelated change. Restoring approved media requires updating the
import ledger and focused regression expectations together.

## Keep theme changes maintainable

Use `quartz.config.yaml` for the palette and `quartz/styles/custom.scss` for
site-specific styles. Avoid changing the upstream engine for ordinary visual
work. Check light/dark themes, keyboard focus, and narrow/wide layouts.

Maintainers merge reviewed changes into `main`; its successful workflow
publishes the site. See
[[Publishing and Rollback|Publishing-and-Rollback]] for the release process.

## Updating this Wiki

Edit website setup, CSS, JSON/configuration, and maintainer documentation here
instead of adding it to `content/`. GitHub Wiki has its own Git repository and
history; a Wiki edit does not trigger a website deployment.

Preserve existing Wiki content and use its revision history for recovery.
Never put credentials, private paths, or unpublished private notes in either
repository. Website changes still go through normal pull requests.
