# MuseRush Open Data (`diatomfoundry/muserush-open-data`)

Initial genesis open-data snapshot (`v2026.12.07`, 7-day verified & unrevised catalog version stability) from [MuseRush (灵感潮)](https://www.muserush.net/).

> **Scope & License Boundary / 开放范围与许可声明**
> - **Genesis Snapshot Stability Criterion (`genesis_catalog_stability`) / 创世快照稳定口径**：MuseRush opened anonymously to the public on **`2026-12-07T07:05:33Z`** (`2026-12-07 15:05:33 UTC+8`, deployment `dphmxnknn96x`); prior to launch, the site operated under pre-launch private gating (`protected_private`). Therefore, this initial genesis snapshot **`v2026.12.07`** does **NOT** claim 168 hours of prior anonymous public web visibility. Instead, per explicit owner authorization, every exported `(dataset, lang, id)` is verified unchanged (identical canonical SHA-256 across all catalog snapshots in the 7-day window `<= 2026-11-30T09:04:23Z`) in MuseRush's catalog repository and remains live/unwithdrawn today. **Starting `2026-12-14T07:06:00Z` (`2026-12-14 15:06 UTC+8`) onward, all incremental releases permanently switch to `public_visibility` mode**, requiring `>= 168h` of real anonymous public web visibility anchored on actual public deployments (`max(first_publicly_visible, last_revised, republished_after_withdrawal) <= cutoff_utc`; records without public-deployment evidence are held back).
> - **What IS included**: Strictly `field_rights.json`-mapped catalog fields across 6 languages (`en`, `zh`, `fr`, `es`, `ru`, `ar`), plus the single non-official general mock-jury criteria sample `default-video` (`jury.criteria.ours`, zero `personas`).
> - **License boundary**: **CC BY 4.0 applies ONLY to `our_original_analysis` (`cc_by_4_0`) fields** explicitly listed in [`DATA_RIGHTS.md`](./DATA_RIGHTS.md). Objective facts (`fact` / `facts_cite_source`) require citing the primary official source.
> - **What is NOT open-sourced here**: MuseRush application & MCP source code, backend database, ALL `internal_only` fields (`rule_checked`, `rule_coverage`, `jury.personas`, `jury.red_flags`, `skills_and_code`), ALL `third_party_text` verbatim quotes/images, affiliate `/go/` links, and unmapped datasets (`cases`/`workflows`, `addons`, `daily`) held back fail-closed until registered in `data/field_rights.json`.
> - **Need real-time updates, deadline checks, or MCP tools?** Visit [muserush.net](https://www.muserush.net/) or connect your AI Agent via [muserush.net/agent/](https://www.muserush.net/agent/).

## Snapshot & Continuity Metadata

- **Stability Mode**: `genesis_catalog_stability`
- **Site Public Launch (UTC)**: `2026-12-07T07:05:33Z` (`dphmxnknn96x`, `2026-12-07 15:05:33 UTC+8`)
- **Strict `public_visibility` (`>= 168h`) Enforced From (UTC)**: `2026-12-14T07:06:00Z` (`2026-12-14 15:06:00 UTC+8`)
- **Exported at (UTC)**: `2026-12-07T09:04:23Z`
- **7×24h Cutoff (UTC)**: `2026-11-30T09:04:23Z`
- **Catalog Version Anchor Snapshot (Pre-Launch Private Repo)**: `git:a598b8bca28d` (`2026-11-30T08:52:38Z`)
- **Snapshots Verified Across 7-Day Window**: `19` (continuous identical per-record, per-language SHA-256 content hash intersected with current unwithdrawn live edition)
- **Source Edition Date**: `2026-12-07`
- **Source Content Version**: `c29f3b03c8f811c639a99291c0a9b87d81ae555bbf54d7b0b3c928d748d0ea4f`

## Exported Datasets (Genesis Snapshot: >= 7×24h Unrevised in Catalog & Live Today)

| Dataset | EN Exported / Current | All 6 Langs Exported | EN Held / Omitted |
|---|---:|---:|---|
| `deals` | 45 / 49 | 270 (6 langs) | 1 revised / 3 new / 34 withdrawn |
| `agent_tools` | 214 / 224 | 1284 (6 langs) | 2 revised / 8 new / 0 withdrawn |
| `jury` | 1 / 1 | 6 (6 langs) | 0 revised / 0 new / 0 withdrawn |
| `opportunities` | 164 / 188 | 993 (6 langs) | 20 revised / 4 new / 0 withdrawn |
| `tools` | 124 / 160 | 742 (6 langs) | 28 revised / 8 new / 0 withdrawn |
| `usecases` | 90 / 90 | 540 (6 langs) | 0 revised / 0 new / 0 withdrawn |

## Repository Layout

- `data/<lang>/opportunities.json` — Contest & festival facts + original summaries (`en`, `zh`, `fr`, `es`, `ru`, `ar`)
- `data/<lang>/tools.json` — AI creative tool pricing & rights summaries
- `data/<lang>/agent_tools.json` — Agent tools & MCP servers (no `/go/` redirects, no `install` snippets)
- `data/<lang>/usecases.json` — Agent use cases (no `source_content`)
- `data/<lang>/deals.json` — Creator deals (no `/go/` redirects, no `terms_quote`)
- `data/jury/default-video.json` — Single non-official general rubric criteria sample (`jury.criteria.ours` ONLY; `personas` excluded as `internal_only`)
- `DATA_RIGHTS.md` — Complete 1:1 field-level rights & attribution table generated from `data/field_rights.json`
- `MANIFEST.json` — Export metadata, stability mode, history window audit counts, excluded unmapped datasets, and SHA-256 checksums

## Attribution / 署名方式

- **MuseRush original analysis (`our_original_analysis` / `cc_by_4_0`)**: `MuseRush (https://www.muserush.net/)`, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Objective facts (`fact` / `facts_cite_source`)**: Cite the primary official organizer/vendor URL listed in each record along with the MuseRush verification date.
- Full rights policy: [https://www.muserush.net/license/](https://www.muserush.net/license/)
