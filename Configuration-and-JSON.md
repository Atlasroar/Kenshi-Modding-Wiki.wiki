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

## Navigation JSON

`site/navigation.json` is an ordered array. Each entry has a visible title,
the slug of a published section landing page, and the guide slugs in that section.

```json
[
  {
    "title": "FCS",
    "slug": "fcs/index",
    "guides": ["modding/fcs/complete-guide"]
  }
]
```

This is a shape example, not a replacement for the complete twelve-section file.
Array order is sidebar order. Slugs omit file extensions and must refer to
published pages. Existing guide slugs remain unchanged when their navigation
group changes.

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

Original source fingerprints must not be changed merely because website
formatting or navigation changed. Restoring reviewed media requires updating
the image-marker regression policy and ledger together, not deleting evidence
of a missing screenshot.

## Generated JSON

`public/static/contentIndex.json` is generated search/navigation data. Do not
edit or commit it. The Wiki's maintainer pages must not enter this index.

Never commit credentials, private paths, or expired signed attachment URLs in
any configuration file. Use [[Contributing]] for review and validation steps.
