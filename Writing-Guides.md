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
See [[Navigation and Content Structure|Navigation-and-Content-Structure]].

## Publication checklist

- [ ] The author has approved publication, with the original source credited.
- [ ] Text and media have appropriate reuse permissions.
- [ ] Private notes, account details, and local filesystem links are absent.
- [ ] Internal links and section anchors resolve; unavailable reference pages
      are explicitly marked.
- [ ] Screenshots resolve or have an explicitly approved, visible placeholder.
- [ ] The instructions distinguish tested behavior from open questions.
- [ ] The article remains readable on a narrow screen.

Setting `publish: true` makes a page eligible for the site build. It is not a
substitute for review: do not commit private material even with publication
disabled, because repository history can still expose it.
