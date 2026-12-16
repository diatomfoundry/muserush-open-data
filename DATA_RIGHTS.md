# MuseRush Open Data — Field-Level Rights & Attribution

> **Unreviewed AI Rule Summary Disclaimer / AI 规则摘要未审声明**
> **AI 规则摘要为机器转述、未经人工审核，一切参赛与工具条款以主办方官方原文为准。**
> AI rule summaries (`opportunities.summary`, accompanied by `summary_reviewed: false`) are machine-paraphrased and **not human-reviewed**. They are provided for reference only; always verify all contest eligibility, AI rules, fees, tool availability/shutdown status, and commercial licensing terms directly against the **primary official organizer/vendor source**.

Generated directly from MuseRush's canonical rights registry (`data/field_rights.json` -> `datasets.*.fields`)
and verified 1:1 against every exported projection alias and nested key.

## License Scope (Strict Layer Separation)
- **Objective facts (`fact` / `facts_cite_source`)**: Dates, names, prize amounts, fees, official URLs, operational status (`status`, `available`, `archived`), and factual plan attributes are not copyrightable; cite the primary official source URL alongside MuseRush verification date.
- **MuseRush original analysis (`our_original_analysis` / `cc_by_4_0`)**: ONLY fields marked `our_original_analysis` + `cc_by_4_0` below are licensed under **CC BY 4.0** (attribution: `MuseRush · https://www.muserush.net/`). For `opportunities.summary`, check `summary_reviewed` (`false` = machine-paraphrased, not human-reviewed; official primary source governs).
- **Strictly excluded**: ALL `internal` / `internal_only` fields (including `contests.rule_checked`, `contests.rule_coverage`, `jury.personas`, `jury.red_flags`, `skills_and_code`), ALL `third_party_text` fields (`ai_rule`, `*.quote`, `agent_tools.install`, `jury.criteria.official`, `agent_usecases.source_content`, `tools.logo`, third-party images), affiliate `/go/` redirects, and excluded datasets (`cases`/`workflows`, `addons`, `daily`, `jury`).

## Exported Fields (1:1 Mapped to `datasets.*.fields`)

| Export Dataset | Export Field | Canonical Registry Key (`field_rights.json`) | Layer | Reuse Scope | Policy |
|---|---|---|---|---|---|
| `opportunities` | `id` | `contests.id` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `name` | `contests.name` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `name_en` | `contests.name` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `org` | `contests.organizer` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `form` | `contests.form` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `status` | `contests.status` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `deadline` | `contests.deadline` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `dtime` | `contests.deadline_time` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `dtz` | `contests.deadline_tz` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `edition` | `contests.edition` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `fee_type` | `contests.fee_type` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `fee` | `contests.fee` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `fee_amounts` | `contests.fee` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `prize` | `contests.prize` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `prize_usd` | `contests.prize_breakdown` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `ai` | `contests.ai_allowed` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `ai_url` | `contests.ai_rule_url` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `url` | `contests.url` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `host` | `contests.country` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `host_label` | `contests.country` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `events[].kind` | `contests.events` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `events[].at` | `contests.events` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `verified` | `contests.last_verified` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `opportunities` | `dnote` | `contests.deadline_note` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `summary` | `contests.ai_rule_summary` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `summary_reviewed` | `contests.ai_rule_summary` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `source_notice` | `contests.source` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `hist.state` | `contests.history` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `hist.ui` | `contests.history` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `hist.limits` | `contests.history` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `opportunities` | `hist.src` | `contests.history` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `tools` | `name` | `tools.name` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `status` | `tools.last_verified` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `available` | `tools.last_verified` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `free` | `tools.free_tier` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `commercial` | `tools.commercial` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `src` | `tools.source_url` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `checked` | `tools.last_verified` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `plans[].name` | `tools.plans.*.name` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `plans[].price` | `tools.plans.*.price` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `rights[].commercial` | `tools.rights.*.commercial` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `rights[].ownership` | `tools.rights.*.ownership` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `rights[].watermark` | `tools.rights.*.watermark` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `tools` | `rights[].summary` | `tools.rights.*.note` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `agent_tools` | `name` | `agent_tools.name` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `maker` | `agent_tools.maker` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `home` | `agent_tools.homepage` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `repo` | `agent_tools.repo` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `archived` | `agent_tools.repo` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `auth` | `agent_tools.auth` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `free` | `agent_tools.free_tier` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `checked` | `agent_tools.checked` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `agent_tools` | `summary` | `agent_tools.summary` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `agent_tools` | `verdict` | `agent_tools.verdict` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `usecases` | `id` | `agent_usecases.id` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `cat` | `agent_usecases.category` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `title` | `agent_usecases.title` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `what` | `agent_usecases.what` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `outcome` | `agent_usecases.outcome` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `agents` | `agent_usecases.agents` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `tools[].name` | `agent_usecases.tools` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `tools[].tool` | `agent_usecases.tools` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `tools[].agent_tool` | `agent_usecases.tools` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `tools[].id` | `agent_usecases.tools` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `src` | `agent_usecases.source` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `author` | `agent_usecases.source` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `src_date` | `agent_usecases.source` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `src_type` | `agent_usecases.source` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `checked` | `agent_usecases.checked` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `usecases` | `caution` | `agent_usecases.note` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `usecases` | `contests` | `agent_usecases.contests` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |
| `deals` | `tool` | `deals.vendor` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `deals` | `title` | `deals.offer` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `deals` | `expires` | `deals.expires` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `deals` | `src` | `deals.url` | `fact` | `facts_cite_source` | Objective fact (cite primary official source) |
| `deals` | `cond` | `deals.note` | `our_original_analysis` | `cc_by_4_0` | **CC BY 4.0** (cite MuseRush) |

## Explicitly Excluded Datasets (Unmapped in `field_rights.json`)

| Dataset | Reason |
|---|---|
| `cases` | Not registered in data/field_rights.json (`workflows.json`); excluded fail-closed until registered. |
| `addons` | Not registered in data/field_rights.json (`addons.json`); excluded fail-closed until registered. |
| `daily` | Not registered in data/field_rights.json (`daily.editions`); excluded fail-closed until registered. |
| `jury` | Excluded pending `data/field_rights.json` `_doc` distribution reconciliation (both `jury.personas` and full criteria JSON held back; zero jury files exported). |

## Explicitly Excluded `internal` & `third_party_text` Registry Fields (Never Exported)

- **`agent_tools`** (1 excluded): `install` (`third_party_text` / `third_party_original_license`)
- **`agent_usecases`** (1 excluded): `source_content` (`third_party_text` / `not_redistributable`)
- **`contests`** (87 excluded): `ai_primary_output_restricted` (`internal` / `internal_only`), `ai_rule` (`third_party_text` / `not_redistributable`), `ai_rule_status` (`internal` / `internal_only`), `ai_steps` (`internal` / `internal_only`), `ai_steps.by_step.*.quote` (`third_party_text` / `not_redistributable`), `ai_steps.content_rules.quote` (`third_party_text` / `not_redistributable`), `ai_steps.general.quote` (`third_party_text` / `not_redistributable`), `ai_steps.requirement.quote` (`third_party_text` / `not_redistributable`), `batch1_gaps` (`internal` / `internal_only`), `batch1_notes` (`internal` / `internal_only`), `batch2` (`internal` / `internal_only`), `batch2_gaps` (`internal` / `internal_only`), ... (+75 more)
- **`deals`** (1 excluded): `terms_quote` (`third_party_text` / `not_redistributable`)
- **`jury`** (3 excluded): `criteria.official` (`third_party_text` / `third_party_original_license`), `personas` (`internal` / `internal_only`), `red_flags` (`internal` / `internal_only`)
- **`skills_and_code`** (5 excluded): `engine/*` (`internal` / `internal_only`), `mcp/*` (`internal` / `internal_only`), `private/api/*` (`internal` / `internal_only`), `prompts/*` (`internal` / `internal_only`), `skills/*` (`internal` / `internal_only`)
- **`tools`** (2 excluded): `logo` (`third_party_text` / `third_party_original_license`), `rights.*.quote` (`third_party_text` / `not_redistributable`)
