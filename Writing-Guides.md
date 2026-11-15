# Writing modding guides

| Scope       | Website contributions                   |
| ----------- | --------------------------------------- |
| Format      | Markdown with Obsidian-compatible links |
| Publication | Explicit review and approval            |

A good guide answers one modding question and makes its steps repeatable.
This page is new website documentation; it is not an imported game guide.

Use [[Contributing]] for the pull-request workflow and [[CSS and Theme|CSS-and-Theme]]
for visual work. The public website contains modding guides, not this maintainer
documentation.

## Start with the outcome

Explain what the reader will change, which tools they need, and how they can
tell that the result worked. State the game or tool version when the behavior
depends on it.

Separate a confirmed result from a hypothesis. If a method is still being
investigated, say so instead of presenting it as established behavior.

## Adapt supplied guides

Extract the practical information into focused pages in the relevant modding
sections. Remove filler, repetition, and conversation that does not help the
reader complete the task. Split distinct subjects into separate guides when
that makes the information easier to use.

Preserve important qualifications, exact settings, prerequisites, warnings,
and the distinction between tested behavior and speculation. Do not invent
missing steps or turn an uncertain claim into a confirmed instruction.
Retain source links, credited contributors, and applicable source terms.

External website links belong only on `content/credits.md`. Link to the relevant
Credits section from a guide rather than sending its reader off-site. Preserve
original source URLs there, including tools and related references, with their
actual role clearly labeled.

For Creative Commons material, record the precise license, original article,
revision/history, and the changes made. Keep ShareAlike adaptations under the
required license. Check image reuse rights separately: a wiki's text license
does not automatically license its uploaded images.

Every guide needs an entry in `content/credits.md`, the standalone website
Credits page. Record each source and the actual contributor role: author,
additional instructions, original images, or related reference. Keep local
credits on the guide too. If the supplied material does not identify an author,
state that instead of guessing or treating the submitter as its author.

> [!WARNING]
> Work on a separate test mod and keep a backup before editing a save.
> Include the relevant load order and dependencies when they affect the result.

## Use links that survive publication

On the public website, use folder-qualified links such as `[[fcs/index]]`
when names could be ambiguous. A guide can link to an existing section using
`[[modding/fcs/complete-guide#Introduction]]`. Standard Markdown links are also
supported. GitHub Wiki page links are separate from Quartz website links.

Do not link directly to a drive on your computer. An attachment must be reviewed,
copied into the repository, and referenced using its published relative path.
Do not assume that a screenshot URL with an expiry parameter will keep working.

For approved images, use content-root-relative Markdown paths such as
`![FCS object view](assets/fcs/object-view.png)`. The configured
`markdownLinkResolution: absolute` generates the appropriate nested-page URL.
Do not prepend `../../` or a site-root slash to these source paths.

Record restored media under the source's `adaptations` entry in
`docs/modding-imports.json`: original file page, source URL, permission basis,
local asset, descriptive alt text, dimensions, and hashes. Preserve the initial
collection's historical fingerprints and placeholder audit.

When restoring an originally imported guide, keep its `imagePlaceholders` audit
unchanged. Declare each replacement in `restoredImages` using its original
`index` and approved `sourceFile`. Declare source screenshots added outside that
original audit in `additionalImages`. Reuse the source's existing media records
and local files rather than duplicating assets.

Download original files rather than CDN-negotiated WebP versions or thumbnails,
and verify the source hash. A recorded uploader is not necessarily the original
image creator; use file/history links and label contributor roles accurately.

For the first 17-guide import, the owner requested visible image placeholders.
Keep each marker at the original image location until an approved replacement
is available. A **reference page not imported** notice records an out-of-batch
dependency; do not turn it into a guessed link or an empty article.

## Structure a guide

| Section         | What it should tell the reader                                   |
| --------------- | ---------------------------------------------------------------- |
| Goal            | The specific result the guide produces                           |
| Requirements    | Tools, versions, dependencies, and starting conditions           |
| Method          | Ordered actions, with screenshots only where they clarify a step |
| Verification    | Observable evidence that the change worked                       |
| Troubleshooting | Known failure modes and how to identify them                     |
| Sources         | Author credits, original references, and asset permissions       |

Use headings for long explanations, code blocks for file paths or data, and
tables for comparisons. Avoid layouts that require a wide desktop screen.

## Copy an article starter

Create a descriptive, lowercase Markdown filename in the appropriate
`content/` topic folder. Preserve existing published paths; the original imports
continue to live under `content/modding/`.

```markdown
---
title: Your guide title
description: The specific result this guide helps a reader achieve.
publish: false
tags:
  - kenshi
  - modding
cssclasses:
  - page-kenshi
---

Explain the goal and expected result.

## Requirements

List tools, game/tool versions, and relevant dependencies.

## Method

1. Describe a reproducible action.
2. Explain the next action and any necessary caution.

## Verification

Describe what success looks like and what you actually tested.

## Troubleshooting

Explain known failures and any unverified assumptions.

## Sources

Credit original authors, references, and reuse permissions.
```

The starter is unpublished and will not appear in preview. After text/media
permissions and publication scope are reviewed, set `publish: true` to preview
the article and request review. This flag is not an approval mechanism.

Add the guide slug to the appropriate section in `site/navigation.json` and
link it from that section's landing page and `content/modding/index.md`.
Add or update its entry in `content/credits.md` in the same change.
See [[Navigation and Content Structure|Navigation-and-Content-Structure]].

## Publication checklist

- [ ] The author has approved publication, with the original source credited.
- [ ] Text and media have appropriate reuse permissions.
- [ ] The standalone Credits page lists this guide and its recorded sources
      and contributors, without replacing the guide's own attribution.
- [ ] Private notes, account details, and local filesystem links are absent.
- [ ] Internal links and section anchors resolve; unavailable reference pages
      are explicitly marked.
- [ ] Screenshots resolve or have an explicitly approved, visible placeholder.
- [ ] The instructions distinguish tested behavior from open questions.
- [ ] The article remains readable on a narrow screen.

Setting `publish: true` makes a page eligible for the site build. It is not a
substitute for review: do not commit private material even with publication
disabled, because repository history can still expose it.
