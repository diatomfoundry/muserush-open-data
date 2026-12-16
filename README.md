# MuseRush Open Data (`diatomfoundry/muserush-open-data`)

Delayed (`>= 7×24h` anonymous public visibility) open-data snapshot of verified creator-opportunity data and original analysis from [MuseRush (灵感潮)](https://www.muserush.net/).

> **AI Rule Summary Disclaimer / AI 规则摘要未审声明**
> **AI 规则摘要为机器转述、未经人工审核，一切参赛与工具条款以主办方官方原文为准。**
> All `opportunities.summary` fields carry `summary_reviewed` (`false` = machine-paraphrased, **not human-reviewed**). Always verify contest rules, eligibility, fees, tool shutdown/availability status (`tools.status`, `tools.available`, `agent_tools.archived`, `opportunities.source_notice`), and commercial rights against the **primary official source**.

> **Scope & License Boundary / 开放范围与许可声明**
> - **Public Visibility Delay Criterion (`public_visibility`) / 公开满 7×24h 延迟口径**：Every exported `(dataset, lang, id)` has been anonymously publicly visible on `https://www.muserush.net/` without revision or withdrawal for at least `168h` (`max(first_publicly_visible, last_revised, republished_after_withdrawal) <= 2026-12-09T09:05:32Z`), anchored on verified public deployments (`>= 2026-12-07T07:05:33Z`); records revised within 168h are held back. Withdrawn and expired records are removed from the latest snapshot on the next weekly scheduled update (up to 7 days plus release verification/approval; prior Git commits and older Release tarballs remain archived in history). For expedited removal or takedown requests, contact `support@muserush.net`. （撤回与过期项在最近一次周频更新时从最新快照移除，最长 7 天加发布核准，历史 Git 提交与旧 Release 留档；如需加速删除联系官方邮箱 `support@muserush.net` 处理。）
> - **What IS included**: Strictly `field_rights.json`-mapped catalog fields across 6 languages (`en`, `zh`, `fr`, `es`, `ru`, `ar`) covering 5 datasets (`opportunities`, `tools`, `agent_tools`, `usecases`, `deals`), including provenance & availability flags (`summary_reviewed`, `source_notice`, `status`, `available`, `archived`).
> - **License boundary**: **CC BY 4.0 applies ONLY to `our_original_analysis` (`cc_by_4_0`) fields** explicitly listed in [`DATA_RIGHTS.md`](./DATA_RIGHTS.md). Objective facts (`fact` / `facts_cite_source`) require citing the primary official source.
> - **What is NOT open-sourced here**: MuseRush application & MCP source code, backend database, ALL `internal_only` fields (`rule_checked`, `rule_coverage`, `jury.personas`, `jury.red_flags`, `skills_and_code`), ALL `third_party_text` verbatim quotes/images, affiliate `/go/` links, and excluded datasets (`cases`/`workflows`, `addons`, `daily`, `jury`).
> - **Need real-time updates, deadline checks, or MCP tools?** Visit [muserush.net](https://www.muserush.net/) or connect your AI Agent via [muserush.net/agent/](https://www.muserush.net/agent/).

## Snapshot & Continuity Metadata

- **Stability Mode**: `public_visibility`
- **Site Public Launch (UTC)**: `2026-12-07T07:05:33Z` (`dphmxnknn96x`, `2026-12-07 15:05:33 UTC+8`)
- **Strict `public_visibility` (`>= 168h`) Enforced From (UTC)**: `2026-12-14T07:06:00Z` (`2026-12-14 15:06:00 UTC+8`)
- **Exported at (UTC)**: `2026-12-16T09:05:32Z`
- **7×24h Cutoff (UTC)**: `2026-12-09T09:05:32Z`
- **Public Web Anchor Snapshot**: `pub:2026-12-07:c29f3b03c8f8` (`2026-12-07T07:05:33Z`)
- **Snapshots Verified Across Continuity Window**: `22` (continuous identical per-record, per-language SHA-256 content hash intersected with current unwithdrawn live edition)
- **Source Edition Date**: `2026-12-16`
- **Source Content Version**: `bdcb88a0d123b995e2f21c93b6e5875f62dbce2400eefdf3327c90aa0dd1d296`

## Exported Datasets (`>= 7×24h` Publicly Visible, Unrevised & Unwithdrawn)

| Dataset | EN Exported / Current | All 6 Langs Exported | EN Held / Omitted |
|---|---:|---:|---|
| `opportunities` | 172 / 202 | 1032 (6 langs) | 16 revised / 14 new / 0 ts-held / 0 withdrawn |
| `tools` | 154 / 183 | 924 (6 langs) | 6 revised / 23 new / 0 ts-held / 0 withdrawn |
| `agent_tools` | 219 / 254 | 1314 (6 langs) | 5 revised / 30 new / 0 ts-held / 0 withdrawn |
| `usecases` | 90 / 90 | 540 (6 langs) | 0 revised / 0 new / 0 ts-held / 0 withdrawn |
| `deals` | 44 / 58 | 264 (6 langs) | 1 revised / 13 new / 0 ts-held / 4 withdrawn |

## Repository Layout

- `data/<lang>/opportunities.json` — Contest & festival facts + unreviewed AI rule summaries (`summary_reviewed`, `source_notice`, `en`/`zh`/`fr`/`es`/`ru`/`ar`)
- `data/<lang>/tools.json` — AI creative tool pricing, rights summaries & availability (`status`, `available`)
- `data/<lang>/agent_tools.json` — Agent tools & MCP servers (`archived`, no `/go/` redirects, no `install` snippets)
- `data/<lang>/usecases.json` — Agent use cases (no `source_content`)
- `data/<lang>/deals.json` — Creator deals (no `/go/` redirects, no `terms_quote`)
- `DATA_RIGHTS.md` — Complete 1:1 field-level rights & attribution table generated from `data/field_rights.json`
- `MANIFEST.json` — Export metadata, stability mode, history window audit counts, excluded datasets, and SHA-256 checksums

## Attribution & Takedown / 署名与删除联系

- **MuseRush original analysis (`our_original_analysis` / `cc_by_4_0`)**: `MuseRush (https://www.muserush.net/)`, licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/).
- **Objective facts (`fact` / `facts_cite_source`)**: Cite the primary official organizer/vendor URL listed in each record along with the MuseRush verification date.
- **Expedited removal / correction requests**: Email `support@muserush.net`.
- Full rights policy: [https://www.muserush.net/license/](https://www.muserush.net/license/)
