# Kenshi Modding Wiki implementation plan

## Goal and boundaries

Create a readable, responsive documentation website and wiki using Markdown,
Quartz, and GitHub Pages. Adapt the useful visual ideas in the local Obsidian
setup, rather than copying the desktop application's interface.

The vault is a read-only source. Nothing should automatically publish or
synchronize the entire vault. Only reviewed content and referenced assets belong
in this repository. GitHub Pages hosts a static website; editing remains a
Markdown/Git workflow.

## Source inventory

The initial read-only inspection found:

| Collection          | Markdown pages | Other files          | Initial scope                  |
| ------------------- | -------------: | -------------------- | ------------------------------ |
| Kenshi Modding Wiki |             17 | None                 | First reviewed content import  |
| Kenshi Wiki         |          2,566 | None                 | Later reference-library import |
| Genesis             |             17 | One tech-tree canvas | Optional later section         |
| Kenshi landing note |              1 | None                 | Input for a reviewed homepage  |

Encore is the selected Obsidian theme. Relevant customizations include Kenshi
notebook backgrounds, infobox callouts, and multi-column layouts. The appearance
settings use JetBrains Mono; the Encore overrides select neutral colors and
disable grain. Shade Sanctuary is installed but is not the selected theme.

The Kenshi tree contains no image files. Obsidian's attachment setting points to a
separate media directory. Across the Markdown files, the initial scan found 26
duplicate-basename groups, seven files with expiring media URLs, and several
Obsidian/custom callout forms. These are migration risks, not a complete audit.

Do not commit local absolute vault paths or unrelated Obsidian settings.

## Architecture

- **Generator:** Quartz v5.1.0, imported from its tagged upstream scaffold.
- **Runtime:** Node.js 24 LTS; use the upstream lockfile and `npm ci`.
- **Content:** reviewed Markdown under `content/`.
- **Configuration:** `quartz.config.yaml`, using the matching Quartz 5 format.
- **Presentation:** site-specific styles in `quartz/styles/custom.scss`, with
  shared colors and system-font fallbacks configured in the site configuration.
- **Hosting:** GitHub Actions and GitHub Pages, introduced after local review.
- **Public URL:** use GitHub's actual Pages URL when deployment is configured.
  Until then, configure for the standard repository subpath,
  `atlasroar.github.io/Kenshi-Modding-Wiki`.

Quartz was chosen for Obsidian-compatible links, embeds, frontmatter, and
callouts. A custom application would add unnecessary maintenance. Jekyll is
viable, but requires more adaptation of the current content.

Keep the existing GPL-3.0 repository license. Preserve Quartz's separate MIT
notice in `LICENSE.txt` and document upstream provenance in `THIRD_PARTY.md`.
Do not assume either license grants redistribution rights to imported articles,
images, fonts, or Obsidian themes.

## Milestones

### 1. Document and build the foundation

**Work**

1. Commit this plan to the repository's documentation when the work is committed.
2. Add the pinned Quartz scaffold without upstream demo content, publishing
   workflows, or release automation.
3. Configure the site title, repository subpath, local/system typography,
   navigation, search, article contents, and backlinks. Disable analytics and
   avoid remote font dependencies.
4. Build an original homepage and an original contributor guide demonstrating
   the intended Markdown and callout patterns. Clearly distinguish new site
   documentation from imported game documentation.
5. Style a Kenshi-inspired field manual: restrained sand/parchment surfaces,
   charcoal text, rust accents, and readable light/dark themes. Use original CSS
   rather than redistributing theme snippets before checking their licenses.
6. Document local setup, source boundaries, and the commands used to validate
   the site. Keep generated output and local runtime packages out of Git.

**Acceptance**

- A production build succeeds from repository files alone.
- The homepage and contributor guide link to each other and are searchable.
- Wikilinks, an alias, heading links, tables, nested callouts, and an infobox
  render correctly in the representative content.
- Layout works at 375px and 1440px widths. Navigation remains keyboard-usable;
  tables scroll rather than widening the page; infoboxes stack on mobile.
- Both light and dark themes retain readable text and visible focus indicators.
- Static assets and article links resolve beneath `/Kenshi-Modding-Wiki/`.
- No private vault content or paths, local-filesystem hyperlinks, remote fonts,
  analytics, or unreviewed third-party images are included in the generated
  site. Example game installation paths may remain as instructional text.

**Stop point:** review the visual/content foundation before importing the vault.

### 2. Audit and approve the first content batch

**Prerequisite:** milestone 1.

**Work**

1. Inventory the 17 modding guides with a read-only, explicitly scoped process.
2. Record ownership, source credits, publication approval, proposed destination,
   and asset dependencies for each guide.
3. Build a deterministic source-to-public-path map. Resolve duplicate names with
   qualified paths, never arbitrary first matches.
4. Check wikilinks and Markdown links, aliases, headings, block references,
   embeds, HTML image sources, and links outside the Kenshi tree.
5. Identify missing images, expired media URLs, empty link labels, export
   artifacts, and local-file links. Treat example game installation paths as
   documentation, not automatically as broken website links.
6. Locate only the referenced assets in the media directory. Do not copy the
   whole directory. Preserve unresolved findings explicitly.

**Acceptance**

- A reviewed allowlist covers every guide and asset proposed for publication.
- Each source has a unique destination and clear attribution/permission status.
- Unresolved references are listed, not silently dropped or mapped incorrectly.
- No local paths, private notes, or unrelated attachments enter public history.

**Stop point:** get publication decisions for unclear provenance or private notes.

### 3. Migrate the modding guides

**Prerequisite:** milestone 2 approval.

**Work**

1. Establish the migration pattern with a small image-free pilot, then extend it
   to long FCS references, linked guides, tables, and HTML-image content.
2. Preserve original Markdown where possible; rewrite links using the approved
   path map. Verify wrapped paragraphs and raw HTML against the renderer.
3. Port custom layout behavior only when the representative content requires it.
   Obsidian application/editor selectors should not enter the website theme.
4. Import the remaining approved guides. Per the owner's subsequent decision,
   replace each image reference with a visible, labeled placeholder at its
   original location; do not make missing images a blocker for this batch.
   Import actual media only after separate review.
5. Add populated navigation sections for Getting Started, FCS, Dialogue,
   World & Buildings, Characters & Assets, and Save Editing as content supports
   them. Do not create empty guides to fill the menu.

**Acceptance**

- Approved guides render correctly, are searchable, and preserve source credits.
- Internal links, anchors, tables, and callouts work. Image locations contain
  either reviewed media or an explicitly approved visible placeholder, never
  broken local images or expired signed image URLs.
- Dependencies outside the batch appear as explicit "reference page not imported"
  notices, with meaningful labels. Do not create empty articles, invent links,
  or silently import material outside the approved collection.
- Review mobile navigation and the longest guide before proceeding.

### 4. Deploy the reviewed site

**Prerequisite:** milestone 3 review.

**Work**

1. Add pull-request build checks and a Pages workflow for approved changes on
   `main`. Use locked dependencies/plugins and official Pages artifact/deploy
   actions.
2. Configure Pages to use GitHub Actions and confirm its actual public URL.
3. Use appropriate minimum token permissions and the `github-pages` environment.
4. Verify direct article visits, refreshes, the 404 page, search, navigation,
   canonical URLs, and assets at the real repository subpath.
5. Document publishing and rollback through Git history.

**Acceptance**

- A clean CI checkout builds without the author's local drive.
- The deployed site passes the same content and subpath checks as the local
  build.
- Only reviewed content appears in source history, search indexes, and output.

### 5. Expand the reference library

**Prerequisite:** a stable deployment and separate publication review.

- Review and import the 2,566 reference pages in manageable batches.
- Resolve category/interlanguage export artifacts and duplicate basenames.
- Verify attribution and reuse terms before reproducing third-party text/media.
- Measure full-build size, performance, search usability, and Pages limits.
- Keep reference material distinct from tutorials.
- Decide separately whether Genesis development notes and its tech-tree canvas
  should be public; preview supported canvas rendering before adopting it.
- Consider a one-way allowlisted import command only after publication rules
  are stable. Automatic synchronization is not part of the initial release.

## Validation strategy

Use the smallest checks that demonstrate the milestone's behavior:

- Dependency installation from the lockfile.
- Type-checking and formatting checks for the site's maintained configuration,
  content, and styles.
- A production build.
- Focused generated-output checks for expected pages, working local links,
  search inclusion, custom callout markup, and correct asset paths.
- Browser inspection where available, including both themes and mobile/desktop
  widths. Record limitations rather than claiming visual verification that did
  not happen.

The production build is the source of truth for rendered content. A successful
server startup alone is not sufficient.

## Progress

| Milestone                                    | Status                             |
| -------------------------------------------- | ---------------------------------- |
| 1. Document and build the foundation         | Complete; ready for review         |
| 2. Audit and approve the first content batch | Audit and owner clearance complete |
| 3. Migrate the modding guides                | All 17 imported with placeholders  |
| 4. Deploy the reviewed site                  | Complete; public site verified     |
| 5. Expand the reference library              | Not started                        |

### Foundation completion record

The foundation now includes the pinned Quartz engine, a Kenshi-inspired
light/dark theme, an original homepage, and an original writing guide. The
foundation was completed before the guide imports below. No deployment workflow
was enabled at that point.

Verification performed:

- `npm ci`, `npm run check`, `npm run build`, and `npm run test:site`.
- Generated-output checks for internal links, heading anchors, aliases,
  styles/scripts, search inclusion, custom callouts, and page classes.
- An isolated build proving that notes without explicit publication approval
  and assets referenced only by those notes stay out of HTML output and search.
- Browser inspection of the production output mounted beneath the repository
  subpath, including search-result navigation and direct article loads.
- Both sample pages at 375px and 1440px in both themes: no horizontal page
  overflow, stacked mobile infoboxes, and responsive homepage cards.
- A deliberately oversized table cell scrolls inside its container without
  widening the 375px page. Sampled body and article-link contrast exceeds 7:1
  against the article surface in both themes.

Local verification used a checksum-verified portable Node.js 24 runtime because
Node was not available on the machine's normal command path. Install Node.js 24
LTS for the documented development commands in a regular terminal.

The standard `npm run dev` preview serves from the site root. Production-subpath
verification must use production output: the upstream development renderer
omits the configured basepath even when its server receives `--baseDir`.

### First-batch audit record

The read-only inspection of all 17 modding guides is documented in the
[[first-batch content audit|Content-Audit]], including a proposed unique
destination for every source file.

The audit found 11 referenced local images not located by filename and 35 remote
image references with expired URL timestamps. Local article dependencies include
10 missing section-index links, seven references to five notes outside the
batch, and one other unresolved article target. Five internal links have empty
labels, and 26 category/interlanguage-style export links need review.

The owner explicitly confirmed clearance for all 17 guides with original
credits and license terms preserved. That decision is recorded in the content
audit. It does not extend to the larger reference library or replacement media.
Development/clipping material in `Tech Overhaul Notes.md` was deferred from the
pilot, then reviewed and included as development notes in the full batch below.
No vault files have been modified.

### Three-guide pilot record

The approved first pilot contains:

- `Color Map for Armors Guide.md`, including its glossary.
- `Creating a New Race Guide.md`, with its WIP status and existing warning
  against copying others' textures retained.
- `Fast Healing Beds.md`, presented as a short tip.

Each imported page preserves the original game instructions, date, and relevant
metadata, records its source filename and original SHA-256, and includes a source
and migration notice. Category export links are represented as tags rather than
broken navigation. No new license has been assigned to the source material.

An original modding landing page links the three imports from the homepage.
The other 14 guides and all referenced media remain outside the pilot.

Pilot verification includes a production build, type/format checks, generated
link and search checks, and a regression check for source notices and WIP
status. Tag pages are enabled so imported tag metadata does not create broken
links. The existing publication-filter check still excludes unpublished notes
and their unreferenced assets.

All three imported articles were inspected in the browser at 375px and 1440px
in both themes. They retain their source notices, the armor glossary renders as
a table, the race guide retains its WIP warning, and neither article content nor
Explorer navigation escapes the viewport or repository subpath. Original vault
fingerprints remain unchanged for all 17 audited guides.

**Pilot next step (historical):** review the pilot, then continue with the
remaining guide dependencies in small batches. The full-library migration and
Pages deployment were not yet complete at this checkpoint.

### Complete modding-batch record

The owner subsequently requested the remaining pages without waiting for image
recovery:

> Wherever an image SHOULD be simply add a line or something like "Place relevant image here"

This supersedes the earlier requirement to resolve media before importing
image-dependent guides. All 14 remaining guides are now imported, for **17 total**.
The source vault stays read-only and the larger reference library and separate
Genesis collection remain outside this batch.

The [import manifest](https://github.com/Atlasroar/Kenshi-Modding-Wiki/blob/main/docs/modding-imports.json) records each source filename,
SHA-256, canonical public slug, original image location, and pending article
reference. It contains no absolute vault paths or signed media URLs.

Completed work:

- Added **46 labeled image placeholders** at the original Markdown/HTML image
  locations: FCS 33, Find Specific Dialogue 4, Name Database 3, Buildings 2,
  In Game Editor 2, Three Person Conversations 1, and Vendor Lists 1.
- Repaired ten section-index links and the two links between imported guides.
  Filled empty labels and converted category export navigation to tags.
- Marked eight out-of-batch article references explicitly rather than creating
  broken links, guessing destinations, or importing uncleared dependencies.
- Organized the homepage and modding index into FCS, Dialogue, World & Buildings,
  Characters & Races, Assets & Animations, and Save Editing.
- Preserved original credits, source URLs, warnings, and WIP status. Promoted
  existing FCS/dialogue section labels into headings for usable contents lists.
  Kept Tech Overhaul Notes clearly labeled as development notes and corrected
  misleading clipping metadata without inventing an author.
- Extended generated-site checks to cover all 17 searchable/reachable guides,
  source notices, original warnings/credits, all 46 image markers, and all eight
  explicit reference notices. Instructional installation paths are allowed;
  local-file hyperlinks and private user/vault paths are not.

The next milestone is deployment preparation after local review. Screenshot
restoration is follow-up content work, not a prerequisite for this approved
placeholder version. No game instructions have been independently retested.

Completion validation: `npm run check`, `npm run build`, and all six
`npm run test:site` checks pass. The modding index, long FCS guide, dialogue
reference, and HTML-image dialogue guide were checked at 375px and 1440px in
both themes: no horizontal page overflow, and every image marker fits its
container. Direct article and in-app navigation work under the production
repository subpath. All 17 original source fingerprints remain unchanged.

### Publication preparation

The owner requested a new pull request and publication, and explicitly approved
merging the setup PR once its checks pass.

`.github/workflows/site.yml` checks pull requests and `main` using Node.js 24,
locked dependencies, type/format checks, a production build, and the full
generated-site checks. Only a successful `main` build uploads a Pages artifact
and enters the deployment job. Pull requests cannot deploy.

Official actions use verified commit pins. Builds have read-only repository
access; Pages write and OIDC permissions are scoped to deployment through the
`github-pages` environment. The workflow retains environment protection.

GitHub reports the project URL as
<https://atlasroar.github.io/Kenshi-Modding-Wiki/>. Its previous legacy
branch-source setting was switched to GitHub Actions for release.
[[Publishing and Rollback|Publishing-and-Rollback]] documents the release path and recovery.

### Publication completion

The setup PR was merged after its checks passed. The `main` workflow built and
verified the merged source, then successfully deployed through `github-pages`.
The actual public homepage and direct FCS article return successfully; live
search contains all 17 imported guides and the FCS article retains its 33
image markers. Live search was exercised and opened Vendor Lists under the
correct repository subpath; the custom missing-page response returns HTTP 404.

Public site: <https://atlasroar.github.io/Kenshi-Modding-Wiki/>.

### Next iteration: contribution and CSS foundation

The next review batch adds a contributor hub, copyable article starter,
repository contribution guide, issue form, PR checklist, and CSS/theme
documentation. The palette and visual design remain unchanged.

This work explains the review/publishing workflow, source and media boundaries,
opt-in classes, existing color tokens/components, and mobile/light-dark review.
It is separate from the already published first release; the larger reference
library and actual screenshot restoration remain outside scope.

The contributor hub and both writing/theme guides pass generated navigation
and search checks. All seven site checks pass. Browser review at 375px/1440px
in both themes found no page overflow, including the article starter and CSS
examples. The issue form parses successfully. These next-iteration changes
remain local for review and have not changed the published first release.

### Current direction: separate website and Wiki

The owner's latest direction supersedes the earlier on-site contributor hub:

- The public website is for average modders and contains modding guides.
- This GitHub Wiki is the website knowledge base: setup, CSS, JSON,
  configuration, contribution guidelines, publishing, and technical decisions.
- Maintainer pages are removed from website content/search; their old public
  URLs become no-index redirects to the corresponding Wiki pages.
- The sidebar has twelve ordered sections: FCS, World Editor, Dialogue,
  AI Packages, World States, Races, Characters, Faction, Town, 3D Assets,
  Animations, and reKenshi. Section landing pages explain real coverage gaps.
- All 17 original guide URLs, source fingerprints, credits, warnings,
  image markers, and out-of-batch reference notices remain intact.

The earlier broad reference-library expansion milestone is no longer the next
content goal. Expand reviewed modding-guide coverage within these twelve
sections instead. Do not bulk-import the general game-reference collection or
fill missing topics with invented instructions.

`site/navigation.json` controls section order and membership;
`site/GuideNavigation.tsx` renders accessible server-side navigation without
changing upstream Quartz. Native details controls provide section expansion.
Website changes follow the pull-request and GitHub Pages release workflow.

The separated website passes type/format checks, its production build, and all
eight generated-site checks. Browser review at 375px and 1440px in both themes
confirmed the requested sections, current-guide expansion, no horizontal overflow,
mobile menu toggling, Escape focus restoration, and breakpoint updates.
All 46 image placeholders and eight unavailable-reference notices remain.

### Guide-only website release with reKenshi

The owner requested publication of the prepared website changes and a reKenshi
section immediately after Animations. The resulting twelve-section layout was
released through [PR #2](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/2)
after its checks passed. The main release commit is
`661087382cdd07355abd1232c4cd4c2bc63683b2`.

The reKenshi landing page clearly marks its coverage as forthcoming; no new
game instructions or unsupported installation advice were invented. Its position,
active section, mobile behavior, and lack of horizontal overflow were checked at
375px and 1440px in both themes. All eight generated-site checks passed.

The public website now uses the guide-only layout, with retired maintainer URLs
redirecting to this Wiki. The Wiki remains independently published.

### Credits release and first supplied guide

Credits and the internal-only linking rule are published through
[PR #3](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/3), release commit
`8bab451923d4f8e2a4f485846e6af2a7598e3367`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43750461532)
succeeded. Live Credits contains attribution for all 17 original guides; the
homepage and FCS guide have no external website links. Original source URLs and
the website-maintainer links remain available on Credits.

The first newly supplied source is Kenshi Wiki's **Using the FCS**, revision
**92817**. Its text snapshot is fingerprinted in the import manifest, separately
from the unchanged 17 original source fingerprints.

Initial preparation, before image permission was confirmed:

- Four task-based FCS pages: interface/launch, searches/bulk editing, mod
  management, and error checking. All source sections are covered, including the
  17 documented error types, without replacing the existing complete-guide URL.
- Source/history attribution, Cattrina's Steam-upload contribution, recommended
  Shidan/Boron/Canin references, CC BY-SA 3.0 text terms, and adaptation changes
  recorded on Credits. Guide pages link internally.
- Thirty named source-image positions retained as placeholders. Fandom's
  licensing guidance excludes automatic image coverage, Kenshi Wiki's Copyrights
  page specifies text, and these screenshot file descriptions contain no separate
  image license. The generic footer is not recorded as a verified screenshot
  license.
- Production type/format checks, build, and all eleven site checks pass.
  All four new pages fit 375px and 1440px in both themes, with no document/article
  overflow and exactly one current navigation item. The prepared build has 36
  published Markdown files; this is not the current deployed artifact.

Remaining steps at that stage:

1. Establish screenshot-specific reuse permission or a documented image license.
   Image acquisition/publication remains blocked; text preparation is complete.
2. If reuse is established, inspect and restore each source image with meaningful
   alt text and local asset paths, retain provenance, and update the image audit
   and regression checks without discarding the historical import evidence.
3. Review the completed guide batch, release it through the normal PR/Pages
   workflow, and verify its actual public navigation, search, credits, and media.

### Permission-confirmed FCS screenshot restoration

On 2026-11-15, the owner explicitly confirmed permission from the Kenshi Wiki
team to reuse the screenshots. All 30 source images are now restored in the
four focused FCS guides, with descriptive alt text and local asset paths.
Original file pages and uploader roles are listed on Credits; the import
manifest records permission, source SHA-1, downloaded SHA-256, dimensions, and
the source-to-guide mapping. No original image contents were altered.

The CDN negotiates WebP even for `.PNG` source URLs. The import requests
`format=original` and checks PNG dimensions and the original source hash.
Root-relative Markdown asset paths match Quartz's existing absolute-link
resolution and preserve the GitHub Pages repository subpath.

Cattrina's annotated Steam-upload screenshot also contributes an accessible
text checklist, including the source's square JPEG thumbnail guidance, version
updates, dependency checks, and initial private visibility recommendation.
These are source recommendations, not claims of independently tested behavior.

All eleven production site checks pass, including verification of every restored
image's original bytes and source credit. The build emits 129 files from 36
published Markdown inputs. The 17 original guide URLs and fingerprints,
46 initial migration markers, and eight unavailable-reference notices remain
unchanged. Browser review covered all four guides and Credits at 375px and
1440px in both themes: every image loaded, there was no document/article
overflow, and each page had exactly one current navigation link.

Released through [PR #4](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/4),
merge commit `6caaa9405428e7007f35e53338056891547b4a6e`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43766126075)
succeeded. All four live guides return HTTP 200, all 30 public image files match
their recorded original SHA-256 hashes, all 21 guides are searchable, and the
live Credits page retains the text license and every original screenshot link.
No outbound website links appear in the new guides.

## Follow-up: restore screenshots on the existing complete-guide URL

The first screenshot release restored images on the four new task-based guides,
but left the existing complete-guide page with its original placeholders.
The compatibility correction preserves that published URL and its original
text while reusing all 30 approved Wiki screenshots. It replaces 29 original
image positions and adds the source's Steam-upload subsection and screenshot.
Credits and the complete guide directory now describe both sets of pages.

Four legacy illustrations are absent from the supplied article: the
deprecated-fields/Izumi comparison, ToDo list, artifacts list, and artifact
spawn locations. Their original markers (indices 5-8) remain visible.
The original 46-position audit and imported source fingerprints are unchanged;
approved reuse is recorded separately in `restoredImages` and `additionalImages`.

`npm run format`, `npm run check`, `npm run build`, `npm run test:site`, and
`git diff --check` passed. All twelve site checks pass, including a regression
for the exact complete-guide route. Browser review at 375px and 1440px in both
themes confirmed all 30 images loaded and article content remained within
its width, with exactly one current navigation item.

Released through [PR #5](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/5),
merge commit `2a1ae8cb5e6e3a4203ac490f8e59ad03289de69d`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43767796859)
succeeded. The exact
[complete-guide URL](https://atlasroar.github.io/Kenshi-Modding-Wiki/modding/fcs/complete-guide)
returns HTTP 200 with 30 screenshots, each matching its recorded original
SHA-256 hash, four remaining placeholders, and no outbound website links.

## Follow-up: consolidate FCS into one guide

The owner approved consolidating the four task pages into the existing
complete guide, removing the introductory learning-path/Sources block, and
deleting the separate pages without redirects. Publication was approved
separately after local verification. The owner also requested an ask-first
workflow for this repository: confirm proposed changes and publication before
proceeding.

Before deletion, the four pages were compared with the complete guide.
The full accessible Steam-upload checklist, copyable search examples,
selection/dependency warnings, and color-key distinction were incorporated.
All core workflows, 30 original screenshots, and 17 documented error types
remain on the single guide. The original 17-guide provenance records,
source fingerprint, screenshot permissions, immutable media metadata, and
46-position image audit are unchanged. Media destinations and positions now
identify the complete guide; Credits retains the source and license scope.

`npm run format`, `npm run check`, `npm run build`, `npm run test:site`, and
`git diff --check` passed. All twelve site checks pass; 125 files are emitted
from 32 published Markdown inputs. Browser review at 375px and 1440px in
light/dark confirmed all images loaded, all 17 error rows rendered, no
article overflow, and exactly one current navigation item.

Released through [PR #6](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/6),
merge commit `5d5f3dd3af01a491786787c3e70be792b1f97fe0`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43769082672)
succeeded. The exact
[complete-guide URL](https://atlasroar.github.io/Kenshi-Modding-Wiki/modding/fcs/complete-guide)
returns HTTP 200 with the consolidated instructions, all 30 verified original
image hashes, all 17 error types, four legacy placeholders, and no outbound
website links. All four retired URLs, including their `.html` forms, return
HTTP 404 without redirects and are absent from search.

## Follow-up: simplify Credits and remove misplaced files

The owner approved a partial update while the two supplied Steam guides could
not be retrieved, then approved publication separately. No new dialogue guide
was created from unverified source material.

Credits now uses short descriptions of information used, direct recorded source
links, and backlinks to the relevant guide pages instead of contributor and
per-image tables. Required Kenshi Wiki attribution/history, CC BY-SA 3.0 license
scope, and screenshot reuse permission remain. Detailed original file links,
uploader roles, dimensions, permissions, and hashes remain in the linked import
record. Older notes without a recorded public source URL are identified
explicitly; no URLs are guessed.

Tech Overhaul Notes and Fast Healing Beds were deleted without redirects as
misplaced files. Their active navigation and directory links were removed.
Separate `retiredGuides` entries preserve the distinction between the historical
17-guide import audit and the 15 remaining published guides. All original guide
records and FCS adaptation/media records remain unchanged.

`npm run format`, `npm run check`, `npm run build`, `npm run test:site`,
`npx prettier scripts/site.test.mjs --check`, and `git diff --check` passed.
All twelve site checks pass; 122 files are emitted from 30 Markdown inputs.
Browser review of Credits and the FCS guide at 375px/1440px in light/dark
confirmed no article overflow, one current navigation item, no Credits tables,
and all 30 FCS images loaded.

Released through [PR #7](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/7),
merge commit `44c753a04fd63d2ee5815228a350e3023cb1b338`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43774418039)
succeeded. Live Credits returns HTTP 200 with no tables and backlinks to all
15 active guides. License and provenance links remain accessible. Both removed
URLs, including their `.html` forms, return HTTP 404 without redirects and are
absent from search. The FCS guide retains all 17 error types and all 30 images,
each verified against its original SHA-256 hash.

### Dialogue source material (resolved)

The requested dialogue guide originally awaited complete text from
[Kenshi Modding 101: FCS and Dialogue](https://steamcommunity.com/sharedfiles/filedetails/?id=1444279946)
and [Simple Dialogue Modding Guide](https://steamcommunity.com/sharedfiles/filedetails/?id=804686889).
Web fetch, local HTTP retrieval, and browser access failed. Local Wiki notes
reference these guides but are not complete copies. Pasted or uploaded source
text was needed before source-specific coverage could be verified. The owner
subsequently supplied saved webpages and resource folders, approved the combined
guide and screenshot republication, reviewed the local preview, requested the
three-person conversation consolidation, and approved publication.

## Follow-up: publish the combined dialogue guide

Released through [PR #8](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/8),
merge commit `b2794ee61112664828faab342fdd89bcd1d60814`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43777356779)
succeeded for that exact merge commit.

[Creating Dialogue in the FCS](https://atlasroar.github.io/Kenshi-Modding-Wiki/modding/dialogue/creating-dialogue)
combines the two supplied Steam tutorials into original explanations of
packages/events, NPC/player trees, word swaps, conditions/effects, assignment,
and testing. Ten relevant original screenshots were copied with owner-confirmed
republication permission and recorded hashes/dimensions. Only public guide
content was read offline; saved HTML, account/header data, scripts, styles,
decorative images, and unrelated media were not published. No reuse license was
invented for the Steam sources.

The complete Three Person Conversations with Player guidance is now an ending
section, retaining host restrictions, alternating player input, specific
interjector checks, host-effect behavior, the missing-interjector warning, its
flow-chart placeholder, and its unavailable-reference notice. The standalone
page was removed without redirects. Navigation and concise Credits backlinks
point to the combined guide; condition/effect and dialogue-search pages remain.
All 17 original import records, 46 audited source image positions, eight
unavailable-reference notices, and FCS media provenance are preserved.

`npm run check`, `npm run build`, `npm run test:site`, and `git diff --check`
passed. All thirteen site checks pass; 132 files are emitted from 30 Markdown
inputs. The guide was reviewed at 375px/1440px in light/dark with all ten images
decoded, no document/article overflow, and one current navigation item.
Current game behavior has not been independently retested.

Live verification confirmed HTTP 200 for the new guide, the ending section and
its retained notices, and all ten original screenshot SHA-256 hashes. The old
three-person URL and its `.html` form return HTTP 404 without redirects and
are absent from search. Credits has both direct Steam source links and no
tables. The live FCS article matches the validated build exactly, with all
30 original screenshot hashes verified.

## Follow-up: wasteland theme, community features, and mobile navigation

The owner approved the desktop and interactive mobile previews, then explicitly
requested a new pull request, merge, and live publication. Released through
[PR #9](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/9), merge commit
`20da071cc29f81b52185b27494a45e01168f754c`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43895045901)
succeeded for that exact merge commit on 2026-11-16.

The homepage combines the supplied Kenshi note's factual overview and Kenshi
Wiki homepage revision 75072 into original prose, with provenance and license
links on Credits. The wasteland-manual theme uses parchment/rust and
charcoal/olive palettes. Graph view appears at the upper right across normal,
folder, tag, and 404 layouts, moving above the article on narrower screens.
Reader mode hides sidebars while keeping an exit control available. Giscus uses
the existing General category and strict pathname mapping; source pages generate
1200 by 630 social-preview images.

Desktop retains a sidebar, while screens up to 800px use a compact title-bar
Navigation dropdown. Home and Discussions come first, followed by twelve
independently collapsible categories and Credits. Each category retains an
Overview link, and the current category starts open. The mobile menu closes
after link selection or outside clicks; Escape restores focus to its toggle.
The direct Discussions link and homepage contribution link to this Wiki are
the only approved exceptions to the Credits-only external-source-link policy.

`npm run check`, `npm run build`, `npm run test:site`, and `git diff --check`
passed. All sixteen site tests pass; the local build emits 188 files from
30 Markdown inputs. Browser review covered 320, 375, 800, 801, 1024, and 1440px,
including light/dark mobile and desktop views, category toggles, breakpoint
changes, reader entry/exit, and SPA navigation. No game instructions were
independently retested.

Live verification confirmed the new homepage and contribution link, navigation
and graph on normal/folder/tag/404 pages, generated social-image dimensions, and
all forty existing FCS/dialogue screenshot hashes. Production browser checks at
375px and 1440px confirmed graph rendering, mobile dropdown and category
behavior, Escape focus restoration, reader entry/exit, and no document overflow.
The live Giscus widget displays its comment form and GitHub sign-in without
posting a test comment. System-font fallback during local social-image
generation remains documented in [[Configuration and JSON|Configuration-and-JSON]].

## Follow-up: nested reKenshi and KenshiLib guides

The owner approved both project overviews and all seven nested wiki topic pages,
and identified the supplied Steam guide as their own creation with permission
to reuse the images. The Steam material is combined into reKenshi Overview;
the existing `rekenshi/index` URL becomes the combined project landing page.
The owner then requested a new PR, merge, and publication. Released through
[PR #10](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/10), merge commit
`e5d3475bb1dcec9d202e46559f7bb8dc962a591d`. The
[Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43906392399)
succeeded for that exact merge commit on 2026-11-16.

The ordered navigation now accepts recursive child sections. The two project
branches retain their own Overview links and independently collapsible topics.
Every ancestor of the current guide starts open, without opening sibling
branches or duplicating the current-page marker.

Nine new guides and 26 unchanged original screenshots have been added, with
source descriptions and backlinks on Credits. The additive `projectGuides`
ledger records source revisions, fingerprints, checked release/header
references, image hashes, dimensions, and consuming pages. Historical import
and missing-image records remain unchanged. Version boundaries, incomplete
audio/ABI documentation, privacy cautions, and the Wwise screenshot/text
version discrepancy remain explicit; game workflows were not retested.

`npm run check`, `npm run build`, `npm run test:site`, and `git diff --check`
passed. The build emits 232 files from 39 Markdown inputs; all 17 site tests
pass. Browser review at 375, 800, 801, and 1440px confirmed active ancestor
chains, closed sibling branches, independent collapse, one current link,
mobile link/outside/Escape dismissal, Escape focus restoration, reader mode,
loaded overview screenshots, and no document overflow. Both light and dark
themes were checked at 375px and 1440px.

Live verification covered all nine new guides plus the homepage, project landing,
complete directory, and Credits. Search contains the nine new pages, all 26 new
screenshot hashes match their originals, all nine new social images are
1200 by 630, and navigation opens only the selected ancestor chain. Production
browser checks at 375px and 1440px confirmed nested navigation, one current
link, graph rendering, mobile Escape dismissal/focus restoration, reader
entry/exit, and no document overflow. The companion navigation and configuration
documentation is maintained in this Wiki rather than on the guide website.

## Follow-up: contribution forms and section-linked discussions

The owner requested dedicated forms for site errors, page submissions, media
submissions, and corrections, with other relevant requests covered as needed.
Five forms now cover those topics plus feature/maintenance improvements.
The chooser links to Discussions and contribution guidance, and blank issues
remain available. Forms distinguish guide content from technical Wiki content
and request public-safe diagnostics and appropriate source/reuse evidence.

The owner created twelve numbered open-ended categories under **Websites
discussions**. `site/navigation.json` records their exact names and IDs.
`site/GuideComments.tsx` reuses the installed Giscus component, assigning each
guide and overview to its top-level navigation category. Nested reKenshi and
KenshiLib pages inherit category 12. Strict pathname mapping preserves one
thread per page; no directory-prefix guessing or arbitrary fallback category
is used. The deleted General category is no longer configured. There were no
existing threads when routing was prepared; no migration or test posts occurred.

The owner explicitly approved a new pull request, merge, and publication.
Released through [PR #11](https://github.com/Atlasroar/Kenshi-Modding-Wiki/pull/11),
merge commit `64ec377c7961a45cf080f4a24decc253a0066650`.
The [Pages deployment](https://github.com/Atlasroar/Kenshi-Modding-Wiki/actions/runs/43912634584)
succeeded for that exact merge commit on 2026-11-16.

`npm run check`, `npm run build`, `npm run test:site`, and `git diff --check`
passed; all 18 site tests pass. Additional validation checked the five YAML
forms, chooser settings, and twelve live category names/IDs. Local browser
review covered comments at 375px and 1440px in light/dark themes without
overflow, and SPA switches retained one widget with the right category and term.

Live verification checked all 36 mapped guides/overviews across the twelve
categories and confirmed no fallback widget on Home, Credits, the complete
directory, or 404. GitHub's main-branch file hashes match all five form files
and chooser configuration; viewing the issue chooser itself requires signing
into GitHub. Production Giscus forms load for Town, Dialogue, and KenshiLib,
with page-specific terms and correct category IDs after navigation. No test
issues, comments, reactions, or threads were submitted. Page discussions are
created on the first comment rather than prepopulated.

## References

- [Quartz v5.1.0 source](https://github.com/jackyzha0/quartz/tree/v5.1.0)
- [Quartz Obsidian compatibility](https://quartz.jzhao.xyz/features/obsidian-compatibility)
- [Quartz configuration](https://quartz.jzhao.xyz/configuration)
- [Quartz GitHub Pages deployment](https://quartz.jzhao.xyz/hosting#github-pages)
