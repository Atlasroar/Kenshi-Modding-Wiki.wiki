# CSS and theme guide

This guide covers the website's presentation, not Kenshi's game assets.
Start from the existing field-manual theme and make one focused change at a time.

## Know which file to edit

| File                        | Use it for                                                    |
| --------------------------- | ------------------------------------------------------------- |
| `quartz.config.yaml`        | Shared light/dark palette, typography, and layout             |
| `quartz/styles/custom.scss` | Site-specific CSS and component overrides                     |
| `content/`                  | Modding guide structure, callouts, tables, and opt-in classes |

The sidebar is rendered by `site/GuideNavigation.tsx`, with its section/guide
mapping in `site/navigation.json`. Desktop uses a permanent sidebar; at 800px
and below a title-bar Navigation dropdown replaces it. Categories collapse
independently in both layouts, with the current category initially expanded.
`site/navigation.inline.ts` handles mobile menu lifecycle and breakpoint changes.
`quartz.ts` installs that site-specific layout.
See [[Navigation and Content Structure|Navigation-and-Content-Structure]].

`custom.scss` supports SCSS nesting and is the normal place for theme work.
Leave upstream `base.scss`, engine components, and plugin sources alone unless
the fix genuinely requires changing their behavior.

Do not paste an entire Obsidian theme or application-only selectors into the
website. Adapt useful ideas with appropriate permission and attribution.

## Use the existing colors

The website uses a wasteland-manual palette: parchment/rust in
light mode and charcoal/olive with warm accents in dark mode. Georgia headings
and system body fonts avoid client-side font downloads. A quiet radial
background replaces the older grid lines. The homepage's `.wasteland-hero` and
`.field-facts` styles are scoped to `.kenshi-home`; they must not restyle guide
content.

The graph panel uses the same article-surface and border variables. Its right
sidebar placement is used on wide screens. At widths of 1200px and below,
the graph moves to a right-aligned header row above the article instead of
Quartz's default below-article placement. The default frame is also used for
the 404 page so navigation and graph remain available there.
Reader-mode CSS uses `:root[reader-mode="on"]`
to hide the sidebars and center the article, while leaving its exit control
outside the hidden regions. Keep that control keyboard-accessible.

The configuration defines matching light/dark values. Prefer their CSS variables
to hardcoded colors so a component remains readable in both themes.

| Variable        | Intended use                         |
| --------------- | ------------------------------------ |
| `--light`       | Main page background                 |
| `--darkgray`    | Body text                            |
| `--dark`        | Strong text and headings             |
| `--lightgray`   | Subtle borders                       |
| `--secondary`   | Links, focus indicators, and accents |
| `--tertiary`    | Secondary accent                     |
| `--highlight`   | Translucent component background     |
| `--field-panel` | Site-specific article surface        |

The `--field-panel`, `--field-rule`, and `--field-shadow` variables are defined
in `custom.scss`, with dark variants under `:root[saved-theme="dark"]`.
Keep typography local/system-based; do not add a remote font dependency for a
cosmetic change.

## Scope a new component

For an article-only treatment, opt in through frontmatter:

```yaml
cssclasses:
  - page-kenshi
  - tutorial-example
```

Then add a narrow selector in `custom.scss`:

```scss
article.tutorial-example .example-panel {
  border-inline-start: 0.25rem solid var(--secondary);
  padding: 0.75rem 1rem;
  background: var(--highlight);
  color: var(--darkgray);
}
```

The article can use that component without affecting other pages:

```html
<div class="example-panel">A short, relevant note.</div>
```

Avoid global `div`, `span`, or heading overrides for a one-page design. Use
semantic Markdown or an existing callout instead when it already does the job.

## Reuse the current components

The [public homepage](https://atlasroar.github.io/Kenshi-Modding-Wiki/)
demonstrates responsive `multi-column` and `paper_gradient_1` callouts.
Quartz also supports nested warnings, an `infobox` callout, and scrollable tables.
These are website features; GitHub Wiki Markdown does not render every Quartz
extension in the same way.

Imported image locations use `.image-placeholder`; unimported article references
use `.pending-reference`. Their wording and visibility are deliberate. Theme
work must not hide these notices or make them look like working links.

## Preview and check

```shell
npm run dev
```

Use the printed local URL. Test the changed page and an unrelated guide at
375px and 1440px in both themes. The existing mobile breakpoint is 800px;
prefer the current responsive patterns before adding another breakpoint.

Check that long titles and code do not widen the page, tables scroll within
their container, and infoboxes stack on narrow screens. Keep readable contrast,
visible keyboard focus, and reduced-motion behavior. Do not use color alone to
communicate a warning or status.

Before requesting review:

```shell
npm run format
npm run check
npm run build
npm run test:site
```

Describe what changed and which sizes/themes you checked in the pull request.
These commands verify the production Pages subpath; the normal development
preview intentionally serves from the root.

Return to the [[website knowledge base|Home]].
