# Dataset Pipeline Implementation Plan
*Chainsaw + DuckDB — `COS40005/data/` Pipeline*

> [!IMPORTANT]
> Implementation goes in `/home/lucianle1024/Documents/GitHub/COS40005/data/`.
> The `COS40005-Personal` repo is **reference only** — do not write code there.

---

## Context: What You Already Have

From your datasets in `COS40005-Personal` (reference):

| Case | Raw Dataset | Raw Events | Evidence Events | Threat |
| :-- | :-- | :-- | :-- | :-- |
| **case_01** | `empire_launcher_vbs.zip` | ~10k–50k | ~350 | VBScript stager + obfuscated PowerShell (Empire) |
| **case_02** | `purplesharp_ad_playbook_I.zip` | **25,993** | **295** | Kerberoasting + lateral movement (PurpleSharp) |

The `evidence.json` files currently exist but were **AI-filtered**. The goal is to reproduce them **deterministically** using Chainsaw + DuckDB going forward for any new cases.

---

## Target Folder Structure in `COS40005/data/`

```
COS40005/
└── data/
    ├── raw/                              ← encrypted zips / raw NDJSON (input, read-only)
    │   ├── case_01/
    │   │   └── empire_launcher_vbs.zip
    │   └── case_02/
    │       └── purplesharp_ad_playbook_I.zip
    │
    ├── cases/                            ← per-case outputs (what pipeline produces)
    │   ├── case_01/
    │   │   ├── case_01_evidence.json     ← DuckDB-filtered (deterministic)
    │   │   ├── case_01_truth.json        ← AI-synthesized + manually reviewed
    │   │   └── case_01_manifest.md       ← documents selection rationale
    │   └── case_02/
    │       ├── case_02_evidence.json
    │       ├── case_02_truth.json
    │       └── case_02_manifest.md
    │
    └── pipeline/                         ← the scripts you write
        ├── requirements.txt
        ├── chainsaw                      ← binary (downloaded, not committed)
        ├── sigma_rules/                  ← Sigma YAML rules for Chainsaw
        │   ├── win_susp_wscript.yml
        │   └── win_susp_powershell_encoded.yml
        ├── 1_detect.py                   ← Step 1: Chainsaw detection
        ├── 2_extract.py                  ← Step 2: DuckDB filtering → evidence.json
        ├── 3_synthesize.py               ← Step 3: AI synthesis → truth.json
        └── run_pipeline.sh               ← runs all 3 steps for a given case
```

---

## Pipeline Flow

```
raw/*.zip  (10k–50k events)
     ↓  unzip + decrypt
[1] Chainsaw + Sigma rules
     → chainsaw_hits.json  (suspicious EventIDs, ProcessGuids, MITRE tags)
     ↓
[2] DuckDB  (SQL over NDJSON)
     → traces ProcessGuid / ParentProcessGuid / LogonId chains
     → extracts exact IOCs (hashes, paths, registry keys, IPs, accounts)
     → cases/case_XX/case_XX_evidence.json
     ↓
[3] AI (LLM)  reads verified evidence.json
     → writes root_cause narrative + remediation_actions
     → cases/case_XX/case_XX_truth.json
     ↓  (downstream, owned by Data Science Lead)
[4] Scorer (scikit-learn)
     → F1 / precision / recall of AI outputs vs. ground truth
```

---

## Script Details

### `1_detect.py` — Chainsaw Detection
- Unzips and decrypts the raw dataset.
- Runs Chainsaw against the NDJSON with your Sigma rules.
- Outputs `chainsaw_hits.json`: matched `EventID`, `ProcessGuid`, `CommandLine`, `Image`, MITRE ATT&CK tags, Sigma rule name.

### `2_extract.py` — DuckDB Filtering → `evidence.json`
- Reads `chainsaw_hits.json` to get the seed `ProcessGuid`s.
- Runs DuckDB SQL to pull the full process tree (parent ↔ child chains), logon sessions, and all correlated events.
- Applies a **deterministic sampling strategy** (like `seed=42` already used in case_02) for background noise.
- Writes `case_XX_evidence.json` (~100–500 events, fully reproducible).

```sql
-- Example: pull process tree around Chainsaw hits
SELECT * FROM read_ndjson_auto('raw_logs.ndjson')
WHERE ProcessGuid IN (SELECT ProcessGuid FROM hits)
   OR ParentProcessGuid IN (SELECT ProcessGuid FROM hits)
ORDER BY EventTime
```

### `3_synthesize.py` — AI Synthesis → `truth.json`
- Feeds verified `evidence.json` + Chainsaw MITRE tags to the LLM.
- Produces a **schema-enforced** `truth.json`:

```json
{
  "scenario_id": "case_01",
  "name": "...",
  "root_cause": "...",            ← AI writes
  "iocs": { ... },                ← DuckDB extracted
  "truth_iocs": [ ... ],          ← DuckDB extracted
  "mitre_techniques": [ ... ],    ← Chainsaw detected
  "remediation_actions": [ ... ]  ← AI writes
}
```

> [!TIP]
> Run the AI output through a quick manual review before committing `truth.json` as the ground-truth key for the study.

### `run_pipeline.sh` — One Command Per Case
```bash
bash data/pipeline/run_pipeline.sh case_01
# runs: 1_detect.py → 2_extract.py → 3_synthesize.py
```

---

## `requirements.txt`
```
duckdb
pandas
```
*(Chainsaw is a standalone binary — no pip needed. AI calls go through the backend's existing `litellm` setup.)*
