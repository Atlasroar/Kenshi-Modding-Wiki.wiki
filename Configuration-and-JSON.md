# Configuration and JSON

Website configuration is maintained in the source repository. This Wiki explains
it; it is not itself input to the Quartz build.

## Quartz configuration is YAML

`quartz.config.yaml` uses the Quartz 5 configuration format. It controls the
site URL, plugins, typography, palette, and default layout.

```yaml
configuration:
  baseUrl: atlasroar.github.io/Kenshi-Modding-Wiki
  publishAssets: referenced
  analytics: null
```

Keep the repository subpath in the base URL. Use local/system fonts and retain
the explicit publication filter. Do not copy a Quartz 4 configuration into this
Quartz 5 project.

`quartz.ts` loads the YAML configuration, installs the documentation redirects,
and overrides the left sidebar with the site-specific navigation component.

## Reading and community features

The wasteland-manual theme uses these installed Quartz components. Most are
enabled in `quartz.config.yaml`; guide comments use the site-specific layout
wrapper described below.

- `@quartz-community/graph`: first in the right sidebar, above the table of
  contents. The compact graph shows direct page connections without tag nodes;
  its expand button opens the full graph. At widths of 1200px and below it moves
  into a right-aligned header row above the article. Folder, tag, and 404 pages
  retain the graph. Its renderer loads third-party graph libraries from a CDN.
- `@quartz-community/reader-mode`: a button above the article. Site CSS hides
  both sidebars and centers a wider reading panel. The exit button stays visible.
- `@quartz-community/comments`: reused by `site/GuideComments.tsx`, placed after
  guide pages by `quartz.ts`. Each top-level navigation section supplies its
  numbered category name and ID in `site/navigation.json`. Nested project pages
  inherit their top-level section's category. Home, Credits, the complete guide
  directory, generated tag pages, and other pages outside guide sections do not
  get a comment widget. Section landing pages do; `comments: false` still opts
  an individual guide out.
  Public repository ID `R_kgDOVvcLwA` and category IDs are not credentials.
- `@quartz-community/og-image`: generates 1200 by 630 WebP social images for
  source pages and adds absolute production image URLs to social metadata.

Giscus requires its GitHub app installed for this public repository, with
Discussions enabled. The owner confirmed installation; the local widget was
verified to show its comment form without posting a test comment. Visitors
authorize Giscus with GitHub to post. Moderate comments in the repository's
Discussions; new page discussions appear when the first comment/reaction is
submitted. Pathname mapping with strict matching keeps preview and production
hostnames from creating separate mappings. Do not change the path or category
mapping casually after comments exist.

The owner created twelve numbered, open-ended categories under the repository's
**Websites discussions** section, from **1 - FCS** through
**12 - reKenshi & KenshiLib**. Category selection follows navigation membership,
not the physical Markdown folder: for example, the town-ownership guide belongs
to **9 - Town** even though its file lives under `modding/save-editing`.
Each page still uses its own pathname-based thread, not one shared topic thread.
The removed General category is no longer configured, and no existing threads
were present when this mapping was prepared. Do not silently route an unmapped
page into Announcements or another guide section. Shared Giscus settings and
the upstream script reuse live in `site/GuideComments.tsx`.

The light/dark Giscus styles are explicitly served by `giscus.app/themes`.
Graph rendering and comments need network access; the guide text does not.
Social images are built on the server, not by a client-side image service.
The installed OG plugin tries Google Fonts then available system fonts; because
the site uses local/system font names, the local preview uses its system-font
fallback. Generated-image tests fail if the required image output is missing.

## Navigation JSON

`site/navigation.json` is an ordered array. Each entry has a visible title,
the slug of a published section landing page, and the guide slugs in that section.
An optional `children` array contains entries of the same shape for nested projects.
Each top-level entry also needs its GitHub `discussion` name and category ID;
child entries inherit that category instead of declaring separate mappings.

```json
[
  {
    "title": "FCS",
    "slug": "fcs/index",
    "guides": ["modding/fcs/complete-guide"],
    "discussion": { "name": "1 - FCS", "id": "DIC_kwDOVvcLwM4DLRZz" }
  },
  {
    "title": "reKenshi & KenshiLib",
    "slug": "rekenshi/index",
    "guides": [],
    "discussion": { "name": "12 - reKenshi & KenshiLib", "id": "DIC_kwDOVvcLwM4DLRcI" },
    "children": [
      {
        "title": "KenshiLib",
        "slug": "rekenshi/kenshilib/index",
        "guides": ["rekenshi/kenshilib/hooks"]
      }
    ]
  }
]
```

This is a shape example, not a replacement for the complete twelve-section file.
Array order is sidebar order. Slugs omit file extensions and must refer to
published pages. Existing guide slugs remain unchanged when their navigation
group changes.
The renderer opens the current guide's complete ancestor chain. Keep a landing
page for each branch and list a guide in only one branch.

See [[Navigation and Content Structure|Navigation-and-Content-Structure]] before
changing membership. Guides should appear once in the sidebar.

## npm metadata and lockfile

`package.json` defines build commands and dependencies. `package-lock.json`
records the resolved dependency tree used by `npm ci`; do not hand-edit it to
upgrade a package. Make intentional dependency changes through npm and review
the resulting lockfile diff.

`.node-version` selects Node.js 24. `.npmrc` contains project installation
settings, not credentials.

## Import manifest

`docs/modding-imports.json` records the original 17 source notes, their SHA-256
fingerprints, canonical guide slugs, image locations, and out-of-batch references.
Generated-site checks consume it, so it remains versioned alongside the code.

The additive `projectGuides` record tracks the reKenshi/KenshiLib wiki revisions,
nine source-page fingerprints and target slugs, the owner-supplied Steam guide,
checked release/header references, and 26 original screenshots. Each image has
its source, hash, dimensions, and consuming pages. It supplements, rather than
replaces, the historical note and missing-image audit.

Original source fingerprints must not be changed merely because website
formatting or navigation changed. Restoring reviewed media requires updating
the image-marker regression policy and ledger together, not deleting evidence
of a missing screenshot.

## Generated JSON

`public/static/contentIndex.json` is generated search/navigation data. Do not
edit or commit it. The Wiki's maintainer pages must not enter this index.

Never commit credentials, private paths, or expired signed attachment URLs in
any configuration file. Use [[Contributing]] for review and validation steps.
