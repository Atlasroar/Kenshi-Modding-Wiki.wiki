# Navigation and content structure

The website is organized for modders rather than by the original export folders.
Its desktop sidebar and mobile Navigation menu start with **Home** and **Discussions**, followed by
these topics in this exact order:

| Section      | Scope                                                               |
| ------------ | ------------------------------------------------------------------- |
| FCS          | Starter guide, in-depth FCS features, and reviewed add-on tools     |
| World Editor | In-game editor workflows and related tools                          |
| Dialogue     | Dialogue searches, conditions, effects, and conversation structures |
| AI Packages  | AI-package structure and behavior workflows                         |
| World States | World-state conditions, outcomes, and testing                       |
| Races        | Creating and configuring a race                                     |
| Characters   | Creating and configuring an individual character                    |
| Faction      | Creating and configuring a faction                                  |
| Town         | Creating and configuring towns in the FCS                           |
| 3D Assets    | Modeling, textures, collision, and navigation meshes, not animation |
| Animations   | Animation-specific workflows                                        |
| reKenshi & KenshiLib | Nested player-setup, file/audio modding, and native-plugin references |

Section landing pages explain current coverage. AI Packages, World States,
and Faction do not yet have dedicated guides. A planned topic is not
a finished tutorial; do not invent game instructions to populate the menu.

## Source locations and public URLs

Section landing pages live under `content/<section>/index.md`. The original
17 guides retain their existing `content/modding/...` paths and public URLs.
Navigation grouping is deliberately independent of that legacy storage layout.

`content/modding/index.md` is a complete directory of the available guides.
Keep its links and section landing pages consistent with the navigation JSON.

Maintainer pages belong in this Wiki. The retired website paths under
`guides/` and the old `contributing` alias are no-index redirects, not searchable
technical articles. `site/documentationRedirects.ts` emits those compatibility
pages and preserves an incoming heading fragment.

## Sidebar implementation

`site/navigation.json` is the ordered section/guide map.
`site/GuideNavigation.tsx` renders native details/summary categories and links
using Quartz's path helper, so the repository subpath works on nested pages.

Only published pages are eligible for topic navigation. The current Home,
topic, guide, or Credits link has `aria-current="page"`. Category labels expand
or collapse their guide lists on every screen size. Each list starts with an
Overview link to its section landing page. The current category starts open;
other categories start closed.

Sections can contain recursive `children` using the same title, landing slug,
and guide-list shape. The combined reKenshi & KenshiLib category contains
separate reKenshi and KenshiLib branches. Each branch has its own Overview link.
A deep guide opens every containing category, while sibling project branches
remain closed. The selected page still has exactly one current link.

Top-level entries also carry the numbered GitHub discussion category name and ID.
`site/GuideComments.tsx` reuses the upstream Giscus component with that category
for every descendant guide and overview. Each page keeps its own strict
pathname-based thread; categories group those threads, not combine them.
Navigation membership is authoritative, even for legacy files whose directory
does not match their displayed section. General directory/tag/404 pages have no
arbitrary fallback channel, and `comments: false` remains supported.

The desktop sidebar stays visible without an outer dropdown. At 800px and
below, a compact title bar provides a Navigation dropdown instead.
`site/navigation.inline.ts` switches this outer disclosure at the breakpoint,
closes the mobile menu after link selection or outside clicks, and returns
focus to its toggle when Escape closes it. Native disclosures support keyboard
interaction without custom category handlers. The mobile panel scrolls within
the viewport rather than pushing the article down.

The automatic file-tree Explorer is disabled. Upstream Quartz components remain
unchanged; `quartz.ts` supplies the site-specific left layout.

Credits is a standalone navigation link after the twelve modding sections,
not another expandable topic. Its content is maintained in `content/credits.md`,
and the link appears only when that page is published. Keep an entry there for
every guide listed in the topic navigation, including original contributors
and source references.

External source links are centralized on Credits. The approved exceptions are
the sidebar's direct GitHub Discussions link and the homepage contribution
blurb's direct GitHub Wiki link. `site/SiteFooter.tsx` keeps
the footer internal and points to Credits for the source repository, website
Wiki, and Quartz acknowledgement. The stock external-link footer is disabled.

## Adding a guide

1. Follow [[Writing Guides|Writing-Guides]] and keep the scope modder-facing.
2. Keep existing slugs stable; give new files descriptive names.
3. Add the published slug once to the relevant navigation entry.
4. Link it from the section landing page and complete guide directory.
5. Add its source and contributor entry to the standalone Credits page.
6. Run the focused site checks and inspect desktop/mobile navigation.

Do not silently reclassify animations as modeling, in-game editing as FCS town
creation, or race creation as individual character creation.
