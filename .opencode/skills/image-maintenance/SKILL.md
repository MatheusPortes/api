---
name: Image Maintenance
description: Audit, download, standardize, visually verify, and commit Genshin character, weapon, and artifact images from HoYoWiki.
---

Use this skill whenever adding images for new entities, filling missing image categories, or normalizing existing image dimension outliers under `assets/images/{characters,weapons,artifacts}`.

## 1. Required Context

1. Read `../../specs/data-conventions.md`, `../../specs/entity-research.md`, and `../../specs/git-workflow.md`.
2. Inspect the target entity's local record (`assets/data/<type>/<id>/en.json`, when present) and any existing files in `assets/images/<type>/<id>/`.
3. Never commit AI artifacts (`AGENTS.md`, `opencode.json`, `.opencode/`) to application delivery branches; version AI artifacts only on `agent`.

## 2. Official Source Endpoints (HoYoWiki)

Use the HoYoWiki static API with headers `x-rpc-language: en-us`, `x-rpc-wiki_app: genshin`, `Origin: https://wiki.hoyolab.com`, and `Referer: https://wiki.hoyolab.com/`:

- Catalog list (`POST https://sg-wiki-api-static.hoyolab.com/hoyowiki/genshin/wapi/get_entry_page_list`):
  - `menu_id: "2"` — Characters
  - `menu_id: "4"` — Weapons
  - `menu_id: "5"` — Artifacts
- Entity detail (`GET https://sg-wiki-api-static.hoyolab.com/hoyowiki/genshin/wapi/entry_page?entry_page_id=<id>`).
- Always URL-encode non-ASCII characters in HoYoWiki image paths before downloading.

## 3. Target Dimensions, Format, and Naming

Save all source image files **without filename extensions** in **high-quality WebP** (`quality=92`, `method=6`, `RGBA` preserving transparency; the API serves WebP/PNG/JPG via Sharp).

| Entity / Category | Target dimension | Fit / mapping rule |
| --- | --- | --- |
| `artifacts/*` | `256x256` | Square Lanczos resize (transparent pad if non-square). Map the 5 pieces (`flower-of-life`, `plume-of-death`, `sands-of-eon`, `goblet-of-eonothem`, `circlet-of-logos`) using each item's inner `position` field in `artifact_list` — **never** trust the outer JSON keys, which HoYoWiki frequently swaps. One-piece sets (`1-piece_bonus` only) keep only `circlet-of-logos`. |
| `weapons/icon` | `256x256` | From `page.icon_url`, square Lanczos resize (transparent pad if non-square). |
| `characters/icon-big` | `256x256` | From `page.icon_url`. Run `pnpm run gen` after changing `icon-big` to regenerate gitignored `128x128` `icon` files. |
| `characters/card` | Proportional fit within `1080x1920` | From `gallery_character.pic` (e.g. `750x1800` scales proportionally to `800x1920`). Preserve aspect ratio without stretching, cropping, or adding opaque bars. |
| `characters/gacha-splash` | `2048x1024` | From `gallery_character.list[key="Avatar"].img`. Center proportionally on a `2048x1024` transparent canvas when the source is not 2:1 (e.g. `1024x1024`). Omit for Travelers without gacha art. |
| `characters/constellation` | `1080x1080` | From `gallery_character.list[key="Constellation"].img`, square Lanczos resize. If omitted on HoYoWiki, check Genshin Impact Wiki `File:<ConstellationName>.png` (only accept full starry-sky artwork matching the `1080x1080` standard, never `*_Shape.png`). |
| `characters/constellation-1..6` | `128x128` | From `Constellation` module `summaryList`, square Lanczos resize. |
| `characters/talent-*` | `128x128` | From `Talents` module `talent` list, square Lanczos resize. Follow Kamisato Ayaka's passive numbering below. |
| `characters/portrait` | Proportional max `1024x1024` (optional) | Use `page.header_img_url` if present on HoYoWiki; do not search external sources if absent. |

### Character Passive Numbering (`Ayaka` Standard)

- `talent-na` — Normal Attack
- `talent-skill` — Elemental Skill
- `talent-burst` — Elemental Burst
- `talent-passive-0` — Utility / overworld passive (*Unlocked Automatically*, e.g. Ayaka's *Fruits of Shinsa*, Aino's *Miniaturized Detection Sensor*); omit for Travelers with only A1/A4 passives
- `talent-passive-1` — Ascension 1 (A1) passive
- `talent-passive-2` — Ascension 4 (A4) passive
- `talent-passive-3`, `talent-passive-4`, ... — Additional combat/regional passives when a character has 4+ passives (e.g. *Night Realm's Gift*, *Moonsign Benediction*, *Witch's Eve Rite*)
- `talent-passive-misc` — Alternate Sprint when present (e.g. Ayaka, Mona)

## 4. Workflow and Verification

1. For new workflows or edge-case characters, calibrate 1 entity at a time before running batches of up to 20 entities in alphabetical order.
2. When normalizing existing low-resolution outliers (e.g. `45x45`, `75x75`, `100x100`, `128x128`), re-download the official HoYoWiki source instead of upscaling blurry local thumbnails.
3. Build a visual contact sheet of downloaded/modified images and inspect it visually before finalizing:
   - Verify all 5 artifact slots match Flower / Plume / Sands / Goblet / Circlet visually.
   - Verify character passive icons match `0` (utility), `1` (A1), `2` (A4), and `3+` (additional).
4. Verify every saved file on disk is readable, has no filename extension, matches target dimensions, and has no corrupt/empty files.
5. Make **one individual English commit per entity** (`<id> - <what was done>`) containing only that entity's `assets/images/...` changes. Do not push unless explicitly authorized.
6. Include a `References` section listing the exact HoYoWiki entity URLs (`https://wiki.hoyolab.com/pc/genshin/entry/<id>`) used.
