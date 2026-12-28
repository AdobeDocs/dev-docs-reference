---
title: Changelog Block
description: Display filterable product release notes backed by structured YAML files using the Changelog component.
---

# Changelog Block

Display interactive, filterable release notes backed by structured YAML files using the `<Changelog>` component. See the [Live Changelog Example](example.md) to preview the rendered component.

## Syntax

```markdown
<Changelog metadata="./changelog-settings.yaml" content="./changelog-data.yaml" />
```

## Parameters

- **content** *(required)*: Relative or absolute path to the data YAML file (for example, `./changelog-data.yaml`) that contains module definitions, optional RSS feed configuration, and release entries.
- **metadata** *(optional)*: Relative or absolute path to the settings YAML file (for example, `./changelog-settings.yaml`) that defines page metadata, release kind labels, archive rules, and filter controls. Required to enable the filter bar; if omitted, the component renders releases with the filter bar disabled.

## Architecture Overview

The Changelog component decouples **release content authoring** from **UI presentation** across three files:

```text
├── example.md               # 1. Host Markdown page with <Changelog />
├── changelog-data.yaml      # 2. Release content (source of truth for releases & changes)
└── changelog-settings.yaml  # 3. Global settings (archive rules, kind labels, filter config)
```

When the page loads, the Changelog decorator automatically:

1. Fetches the release data YAML file (and the settings YAML file, if `metadata` is provided) asynchronously.
2. Populates **Year** filter options dynamically from non-archived release dates and provides a fixed **Month** filter across all 12 months.
3. Renders the interactive filter bar (Year, Month, Type pills, and an optional Module dropdown) when `metadata` is configured, and saves active filters in the URL so readers can share a filtered view by copying the page URL.
4. Groups releases chronologically with deep-link anchor IDs.
5. Highlights attached code snippets with Prism.js.
6. Collapses historical releases into a configurable Archive section.

## Quick Reference: Mandatory vs. Optional Fields

<InlineAlert slots="text" variant="info" />

Only 4 fields are required to publish a standard release entry: `version`, `date`, `type`, and `text` (inside `changes`). Everything else (`modules`, `rssfeed`, `kind`, `title`, `summary`, `breaking`, `list`, `code`, `language`, `action`, `open`) is optional.

| Field | Level | Type | Required | Purpose |
| :--- | :--- | :--- | :---: | :--- |
| `modules` | Root | map | Optional | Map of module IDs to display labels (for example, `auth: Authentication`). |
| `rssfeed` | Root | string | Optional | RSS feed URL displayed by the component and used by the shared RSS generation workflow as the output path (must resolve to an `.xml` file under `src/pages/` for generation). |
| `releases` | Root | array | **Yes** | Ordered list of release entries (newest first). |
| `version` | Release | string | **Yes**\* | Version string (for example, `2.4.0`). Powers card headings and anchor IDs. |
| `date` | Release | string (`YYYY-MM-DD`) | **Yes** | ISO release date. Powers sorting, archive grouping, and Year/Month filtering (Year options come from non-archived release dates; Month uses a fixed list of all 12 months). |
| `changes` | Release | array | **Yes**\*\* | List of individual change items in the release. |
| `kind` | Release | string | Optional | Category badge next to the version (matches `kinds` in settings). |
| `title` | Release | string | Optional | Headline for major releases (for example, `"Platform v2"`). |
| `summary` | Release | string | Optional | Single-line overview, typically used for legacy/archived releases. |
| `breaking` | Release | boolean | Optional | Flags a release (such as a summarized legacy release) as containing breaking changes. |
| `type` | Change | string | **Yes** | Change category: `new`, `improved`, `fixed`, `docs`, `breaking`, `deprecated`, or `removed`. |
| `text` | Change | string (Markdown) | **Yes** | Description of what changed. Supports Markdown links, bold/italic, and inline code. |
| `modules` | Change | list of strings | Optional | Module IDs associated with the change (for example, `[auth, api]`). Omit if unused. |
| `list` | Change | multiline string (`\|`) | Optional | Additional Markdown links or list items displayed beneath the change description. |
| `code` | Change | multiline string (`\|`) | Optional | Code snippet associated with the change. |
| `language` | Change | string | Optional | Syntax highlighting language (for example, `js`, `yaml`, `bash`). Defaults to `js`. |
| `action` | Change | string | Optional | Migration or follow-up instructions for users (commonly paired with `breaking` or `deprecated`). |
| `open` | Change | boolean | Optional | When `true`, renders an indicator badge for known or still-open issues. |

_\* `version` is standard for SDK and product releases and may be omitted for undated or docs-only entries._  
_\*\* Legacy archived releases may provide `summary` instead of `changes`._

## Step-by-Step: Adding a New Release

To publish a new release entry, edit `changelog-data.yaml`:

1. Open `changelog-data.yaml`.
2. Add a new entry at the top of the `releases:` list (newest first).
3. Provide the mandatory fields (`version`, `date`, `changes` with `type` and `text`):

```yaml
releases:
  - version: 2.5.0
    date: 2026-12-01
    changes:
      - type: new
        text: "Added multi-factor authentication (MFA) support."
      - type: fixed
        text: "Resolved an issue where session tokens expired unexpectedly."
```

4. Save the file. The Changelog UI automatically registers the new version, updates **Year** filter options if a new non-archived year is introduced, and renders the release card.

## `changelog-data.yaml` Schema & Field Reference

### Top-Level Fields

```yaml
modules:                      # [OPTIONAL] Module ID -> display label map
  api: REST API
  auth: Authentication

rssfeed: "https://raw.githubusercontent.com/<org>/<repo>/refs/heads/main/src/pages/feed.xml"  # [OPTIONAL] RSS feed URL

releases:                     # [MANDATORY] Ordered list of releases (newest first)
  - ...
```

<InlineAlert slots="text" variant="info" />

**Optional `rssfeed` configuration:** `rssfeed` is only needed if you want to provide an RSS feed for changelog subscribers—otherwise, you can omit it. When `rssfeed` is set, the component displays a **Subscribe to RSS** button pointing to that URL, and the shared RSS generation workflow automatically updates the feed file whenever `changelog-data.yaml` changes. Because the workflow also uses `rssfeed` as the generated feed's output path, the URL must resolve to an `.xml` file inside this repository's `src/pages/` directory (for example, `https://raw.githubusercontent.com/<org>/<repo>/refs/heads/main/src/pages/feed.xml`).

### Release-Level Fields

Each item under `releases:` represents one published version or milestone:

```yaml
  - version: 2.4.0            # [MANDATORY] Version string
    date: 2026-11-18          # [MANDATORY] ISO date (YYYY-MM-DD)
    kind: release             # [OPTIONAL] Key from settings.kinds (e.g. release | docs | maintenance)
    title: "Autumn Update"    # [OPTIONAL] Headline displayed beside the version
    summary: "Brief overview" # [OPTIONAL] High-level summary (used for archived releases)
    breaking: false           # [OPTIONAL] Set true to flag breaking summary releases
    changes:                  # [MANDATORY] List of change items
      - ...
```

### Change-Level Fields

Each item under `changes:` describes a single feature, improvement, fix, or notice:

```yaml
      - type: new                     # [MANDATORY] Change category
        text: "Markdown description"  # [MANDATORY] What changed
        modules: [auth, api]          # [OPTIONAL] Omit if not categorizing by module
        list: |                       # [OPTIONAL] Additional links or list items
          [Authentication guide](https://example.com/auth)
        language: js                  # [OPTIONAL] Code highlighting language (default: js)
        code: |                       # [OPTIONAL] Multiline code snippet (indented +2 spaces)
          const client = createAuthClient({ usePKCE: true });
        action: "Required user step"  # [OPTIONAL] Migration guidance
        open: false                   # [OPTIONAL] Set true for unresolved known issues
```

### Change Types & Badges

The `type` field controls the color-coded badge and type filter pills:

| Value | Badge Label | Spectrum Color | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `new` | New | Blue (`#0265DC`) | New features, methods, or configuration options |
| `improved` | Improved | Blue (`#0265DC`) | Performance gains, UX polish, or enhancements |
| `fixed` | Fixed | Green (`#0A7C52`) | Bug fixes and stability patches |
| `breaking` | Breaking | Red (`#D31510`) | Incompatible API changes requiring user action |
| `deprecated` | Deprecated | Orange (`#E68619`) | Features scheduled for future removal |
| `removed` | Removed | Red (`#D31510`) | Deprecated items that have been deleted |
| `docs` | Docs | Gray (`#6E6E6E`) | New guides, tutorials, or reference updates |

## `changelog-settings.yaml` Configuration Reference

`changelog-settings.yaml` controls page metadata, release kind labels, archive grouping, and interactive filter controls:

```yaml
page:
  title: "Changelog"
  description: "Sample release notes demonstrating all features of the Changelog component, with the newest release first."

kinds:
  release: "Product release"
  docs: "Docs update"
  maintenance: "Maintenance"

archive:
  enabled: true
  label: "Older releases"
  description: "Previously released versions"
  groups:
    - id: "pre-2025"
      label: "Legacy v1.x"
      applies_to:
        before_year: 2025
      hint: "Legacy releases before v2 aren't tagged by module or change type."

filters:
  - id: module
    label: "Module"
    allLabel: "All modules"
    options:
      - id: api
        label: "REST API"
      - id: auth
        label: "Authentication"

  - id: type
    label: "Type of change"
    control: pills
    allLabel: "All types"
    field: type
    options:
      - id: breaking
        label: "Breaking"
      - id: removed
        label: "Removed"
      - id: deprecated
        label: "Deprecated"
      - id: new
        label: "New"
      - id: improved
        label: "Improved"
      - id: fixed
        label: "Fixed"
      - id: docs
        label: "Docs"
```

## Key Authoring Rules

### Optional Modules Behavior

- **When `modules` is omitted**: No module tags render on change cards, and the **Module** dropdown filter is hidden automatically. The UI continues to work with Year, Month, and Type pills.
- **When `modules` is included**: Module tags render beside each change, and the **Module** filter dropdown appears in the filter bar. Keep `modules` keys in `changelog-data.yaml` synchronized with the `module` filter options in `changelog-settings.yaml`.

### Automatic Year & Month Filtering

<InlineAlert slots="text" variant="help" />

Do not hardcode year or month lists in `changelog-settings.yaml`: **Year** filter options are derived automatically from the `date` field (`YYYY-MM-DD`) of non-archived entries in `changelog-data.yaml` (after archived releases are excluded), while the **Month** filter uses a fixed list of all 12 months.

### Multi-line Code Formatting

When attaching snippets with `code: |`, YAML requires consistent relative indentation:

- Every line inside the code block must be indented at least **2 spaces deeper** than the `code:` key.
- Blank lines are allowed inside the block, but no non-empty line may drop below the block's base indentation.

```yaml
      - type: fixed
        text: "Sample showing client configuration."
        language: js
        code: |
          (async () => {
            const client = await initClient({
              apiKey: "<API_KEY>",
              timeout: 5000,
            });
          })();
```

## Copy-Paste Templates

### Minimal Template (Mandatory Fields Only)

Use this template for lightweight release notes without extra metadata:

```yaml
releases:
  - version: 1.0.0
    date: 2026-12-01
    changes:
      - type: new
        text: "Initial product launch."
      - type: fixed
        text: "Fixed connection timeout during initial setup."
```

### Full-Featured Template

Use this template when you want module filtering, code snippets, and migration actions:

```yaml
modules:
  auth: Authentication
  api: REST API

releases:
  - version: 2.0.0
    date: 2026-12-01
    kind: release
    title: "Major Platform Update"
    changes:
      - type: new
        modules: [auth]
        text: "Added support for OAuth 2.0 Single Sign-On."

      - type: fixed
        modules: [api]
        text: "Optimized response payload size and fixed retry handling."
        language: js
        code: |
          import { initClient } from "@example/platform-sdk";

          const client = await initClient({
            apiKey: "<API_KEY>",
            environment: "production",
          });

      - type: breaking
        modules: [auth]
        text: "Removed `v1` authentication endpoints."
        action: "Migrate all authentication calls to `/v2/auth`."
```

## Example

Explore the live interactive component rendered from this repository's sample `changelog-data.yaml` and `changelog-settings.yaml`:

- [Live Changelog Example](example.md)

## Local Development

<InlineAlert slots="text" variant="warning" />

To run and preview the `<Changelog>` component in local development, you must **commit your changes to a branch** (`changelog-data.yaml`, and `changelog-settings.yaml`). Uncommitted local changes to the YAML files will not load in the local preview.

See the [Local Development guide](../../localdev/index.md) for full setup instructions.
