<p align="center"><img src="catalog-banner.jpg" alt="BatoHub Catalog" width="100%"></p>

<h1 align="center">BatoHub Catalog</h1>
<p align="center"><b>The module registry for BatoHub.</b></p>

<p align="center">
  <a href="https://github.com/surdovvadym/BatoHub-Catalog/blob/main/catalog.json"><img alt="Schema-1" src="https://img.shields.io/badge/Schema-1-F59E0B?style=flat-square&amp;labelColor=171F24"></a>
  <img alt="Platform Batocera" src="https://img.shields.io/badge/Platform-Batocera-A5B4BD?style=flat-square&amp;labelColor=171F24">
</p>
<p align="center"><a href="https://github.com/surdovvadym/BatoHub"><b>Get BatoHub</b></a> &nbsp;·&nbsp; <a href="https://github.com/surdovvadym/BatoHub#quick-install">Quick Install</a> &nbsp;·&nbsp; <a href="https://github.com/surdovvadym/BatoHub-Catalog/issues">Report an issue</a></p>

---

BatoHub Catalog is a machine-readable registry of additional component sources for the BatoHub extension platform. It is not a standalone application or an installer.

## How it works

The RC2 backend can fetch `catalog.json` from the `main` branch, validate the schema and source records, and merge those records with the sources included in BatoHub. A validated catalog cache retains source pins and rejects conflicting source changes. The component packages are distributed from their own GitHub repositories, not from this JSON file.

## Current registry

| Source | Component |
| :--- | :--- |
| Central `catalog.json` | `online-demo` — online module installation test |
| BatoHub bundled sources | `batohub`, `reshade` |

ReShade is available separately through BatoHub. A translation and voice module is planned, but is not available in this release.

## Catalog format

The current [catalog.json](catalog.json) uses schema 1:

```json
{
  "schema": 1,
  "components": [
    {
      "id": "online-demo",
      "repository": "surdovvadym/BatoHub-OnlineDemo",
      "asset_template": "batohub-online-demo-{version}.zip"
    }
  ]
}
```

| Field | Purpose |
| :--- | :--- |
| `id` | Component identifier |
| `repository` | GitHub repository in `owner/name` form |
| `asset_template` | Release asset naming template with a version placeholder |

The example is the current registry, not an instruction to install the demo. Registry presence alone does not establish compatibility or package safety. The BatoHub client performs the relevant source and package checks. Do not rename or replace existing component sources without reviewing client validation and cached source pins.

## Using the catalog

1. Install BatoHub using the [SSH or local console guide](https://github.com/surdovvadym/BatoHub#quick-install).
2. Open BatoHub by holding **L3 + R3** for one second.
3. Browse its Catalog and follow the checks and prompts for supported components.

The registry itself requires no separate installation. The current clients use non-prerelease Latest releases for applicable downloads; the catalog does not guarantee automatic updates. See the [RC2 release notes](https://github.com/surdovvadym/BatoHub/releases/tag/v0.2.0-rc2) for restrictions.

## Project ecosystem

- [BatoHub](https://github.com/surdovvadym/BatoHub) — core and installer
- [BatoHub Custom UI](https://github.com/surdovvadym/BatoHub-CustomUI) — interface
- [BatoHub ReShade](https://github.com/surdovvadym/BatoHub-ReShade) — graphics enhancement
- [BatoHub OnlineDemo](https://github.com/surdovvadym/BatoHub-OnlineDemo) — test module

---

*Independent community project; not an official Batocera component.*
