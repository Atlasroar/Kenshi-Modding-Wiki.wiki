# Getting started

## Two separate surfaces

The public GitHub Pages website hosts modding guides for average Kenshi modders.
This GitHub Wiki hosts knowledge about the website itself: setup, CSS, JSON,
contributions, configuration, publishing, and technical decisions.

There is no public account system or in-browser wiki editor on the website.
Website changes use GitHub pull requests; this Wiki has its own Git history.

## Architecture

- Quartz 5 turns reviewed Markdown in `content/` into a static site.
- Node.js 24 and the committed npm lockfile provide the build environment.
- `quartz.config.yaml` configures the generator, plugins, and light/dark palette.
- `quartz/styles/custom.scss` contains the original site-specific theme.
- `site/navigation.json` defines the ordered modding sections and guide membership.
- `site/GuideNavigation.tsx` provides the custom sidebar without modifying
  upstream Quartz components.
- GitHub Actions verifies changes and publishes successful `main` builds to Pages.

The production URL uses the `/Kenshi-Modding-Wiki/` project subpath.

## Local setup

Install Node.js 24, clone the website repository, then run:

```shell
npm ci
npm run dev
```

Open the localhost URL printed by Quartz. The normal preview serves from the
root and watches changes. It does not need the original Obsidian vault.

Before requesting review:

```shell
npm run format
npm run check
npm run build
npm run test:site
```

`npm run test:site` needs a fresh production build. Generated files under
`public/`, dependencies, and caches are not committed.

## Publication boundaries

Only reviewed guide content belongs in `content/`. `publish: true` makes a
page eligible for the build; it does not supply permission or make private
content safe to commit. Assets referenced only by unpublished notes are excluded.

Keep the original vault read-only. Do not copy Obsidian settings, shared
attachment directories, or private notes into either Git repository.

Continue with [[Contributing]], [[Configuration and JSON|Configuration-and-JSON]],
or [[Publishing and Rollback|Publishing-and-Rollback]].
