# SCRUM-114: Case 1 Telemetry Feasibility Study & Dataset Selection Trade-Offs

- **Task Key:** `SCRUM-114` (Parent Epic: `SCRUM-30` Research)
- **Task Summary:** Conduct Case 1 telemetry feasibility study and document dataset selection trade-offs
- **Author:** Le Tuan Huy (Cybersecurity Major / Lead Threat Analyst & Team Lead)
- **Student ID:** 105557145 / SWH02328
- **Unit:** COS40005 - Computing Technology Project A
- **Project Topic:** Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation
- **Sprint:** Sprint 1 (Weeks 7–9)
- **Status:** Completed

---

## 1. Executive Summary & Objective

In Security Operations Center (SOC) environments, evaluating human-AI collaboration requires authentic, realistic telemetry while maintaining rigorous experimental control. For **Case 1: Phishing + Obfuscated PowerShell Execution**, the objective was to identify, benchmark, and select an optimal source dataset to generate a bounded (100–500 rows) multi-feed telemetry package (Sysmon endpoint logs + network event logs) along with an authoritative ground-truth answer key (`case_01_truth.json`).

This feasibility study evaluates four candidate dataset repositories:
1. **OTRF Security-Datasets** (`psh_python_webserver.zip` and `empire_launcher_vbs.zip`)
2. **Splunk Boss of the SOC (BOTS)** (`botsv1`, `botsv2`, `botsv3`)
3. **SAGA Benchmark Dataset** (`saga-tw.github.io/dataset/v1`)
4. **DEDALE Forensic Dataset** (*Recherche Data Gouv*, DOI: `10.57745/Y5JLDG`)

Following systematic comparative analysis across scenario fidelity, ground-truth determinism, telemetry volume, and experimental feasibility, **OTRF `empire_launcher_vbs`** was selected as the primary source for Case 1. The massive, government-backed **DEDALE** dataset and enterprise-scale **Splunk BOTS** datasets were formally placed out of scope due to prohibitive ingestion overhead, context window saturation, and misalignment with timed participant experimental trials.

---

## 2. Evaluation of Candidate Datasets

### 2.1 OTRF (Open Threat Research Forge) Security-Datasets
- **Repository:** [OTRF/Security-Datasets](https://github.com/OTRF/Security-Datasets)
- **Telemetry Type:** Windows Event Logs (EVTX converted to structured JSON), Sysmon (Process Creation ID 1, Network Connection ID 3, Script Block ID 4104), and PowerShell operational logs.
- **Analyzed Candidates:**
  1. `psh_python_webserver.zip` (`datasets/atomic/windows/execution/host/psh_python_webserver.zip`):
     - *Attack Pattern:* Atomic execution simulating a basic PowerShell-invoked Python webserver / local staging service.
     - *Assessment:* While lightweight, the attack profile primarily simulates internal infrastructure staging rather than an authentic, multi-stage initial access download cradle and offensive agent execution.
  2. `empire_launcher_vbs.zip` (`datasets/atomic/windows/execution/host/empire_launcher_vbs.zip`) — **[SELECTED]**:
     - *Attack Pattern:* VBScript launcher (`launcher.vbs`) invoking an obfuscated, Base64-encoded PowerShell Empire agent payload (`powershell.exe -NoP -sta -NonI -W Hidden -Enc ...`).
     - *Assessment:* Perfectly models the Case 1 kill chain. Generates distinct, verifiable process lineage (`wscript.exe` $\rightarrow$ `powershell.exe`), command-line obfuscation, and subsequent C2 callback telemetry.

### 2.2 Splunk Boss of the SOC (BOTS v1, v2, v3)
- **Repository:** [splunk/botsv1](https://github.com/splunk/botsv1), `botsv2`, `botsv3`
- **Telemetry Type:** Multi-index enterprise SIEM telemetry (Sysmon, Windows Event Logs, Suricata, Stream HTTP/DNS, PAN-OS firewall, Active Directory authentication logs).
- **Assessment:**
  - *Strengths:* Exceptional enterprise realism, complete multi-stage APT scenarios, authentic background noise.
  - *Limitations & Trade-offs:* Massive raw volume (tens of gigabytes, millions of events). Subsetting down to a self-contained 100–500 row scenario requires heavy, arbitrary filtering that risks breaking causal process trees or network flows. Furthermore, raw multi-gigabyte log dumps exceed LLM prompt context windows and induce severe analyst fatigue in 20–30 minute human-in-the-loop study sessions.

### 2.3 SAGA Dataset (Security Analysis & Graph Analytics v1)
- **Repository:** [SAGA Benchmark Dataset v1](https://saga-tw.github.io/dataset/v1)
- **Telemetry Type:** Graph-structured system audit provenance datasets (node/edge causality representations derived from system audit logs and DARPA Transparent Computing).
- **Assessment:**
  - *Strengths:* Optimized for Graph Neural Networks (GNNs) and structural causality tracking.
  - *Limitations & Trade-offs:* SAGA is formatted around graph provenance edges rather than chronological, tabular SIEM event streams (Sysmon/Zeek). Front-line SOC analysts and standard React workbench tables expect tabular/JSON event logs. Ingesting raw graph edge-lists into LLMs introduces high token overhead and prompt parsing complexities, introducing confounding variables into the human-AI collaboration benchmark.

### 2.4 DEDALE Dataset
- **Repository:** [Recherche Data Gouv (French National Research Data Repository)](https://entrepot.recherche.data.gouv.fr/dataset.xhtml?persistentId=doi:10.57745/Y5JLDG)
- **Telemetry Type:** Real-world forensic traces, enterprise network/host attack captures, and system telemetry curated by French institutional cybersecurity research teams.
- **Assessment:**
  - *Strengths:* Government-backed, high academic credibility, high-fidelity adversarial activity.
  - *Limitations & Trade-offs:* Extremely massive data volume with complex, heterogeneous collection formats (large PCAPs and unsegmented forensic system captures). Extracting, translating, and distilling a bounded, pristine 100–500 row atomic scenario with verifiable ground truth incurs prohibitive engineering overhead. To preserve Sprint 1 delivery deadlines, DEDALE was formally placed out of scope.

---

## 3. Multi-Criteria Trade-Off Comparison

The following evaluation matrix outlines the criteria used to compare the candidate datasets against the requirements of the COS40005 Capstone project:

| Evaluation Criteria | OTRF: `empire_launcher_vbs` (Selected) | OTRF: `psh_python_webserver` | Splunk BOTS (v1–v3) | SAGA Dataset v1 | DEDALE (doi:10.57745/Y5JLDG) |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Kill-Chain Alignment (Case 1)** | **High** (VBS stager $\rightarrow$ Obfuscated PowerShell C2) | **Medium** (PowerShell HTTP staging only) | **High** (Complete APT campaign) | **Medium** (General audit traces) | **High** (Complex attack campaign) |
| **MITRE ATT&CK Mapping** | `T1566`, `T1059.005`, `T1059.001`, `T1027`, `T1071` | `T1059.001`, `T1071` | Comprehensive enterprise matrix | Graph-level technique labels | Broad operational techniques |
| **Dataset Scale & Boundedness** | **Optimal** (Atomic, easily bounded to 100–500 rows) | **Optimal** (Atomic log trace) | **Prohibitive** (Gigabytes / Millions of rows) | **Moderate to Large** (Graph structures) | **Prohibitive** (Massive forensic captures) |
| **Ground-Truth Determinism** | **Authoritative & 100% Deterministic** (Known Empire parameters) | Deterministic (Known atomic test) | Semi-heuristic (CTF answer key dependent) | Research ground-truth graph | Academic/Government ground truth |
| **LLM Context Window Fit** | **Directly Compatible** (Zero lossy truncation required) | Directly Compatible | Requires severe lossy filtering | Requires custom graph prompt translation | Requires heavy forensic extraction |
| **Analyst Trial Suitability (20–30 min)** | **Optimal** (Focused triage without fatigue) | Too narrow / low complexity | High risk of noise-induced fatigue | Non-standard SOC log layout | Overwhelming forensic footprint |
| **Schema Compatibility** | Native Windows Sysmon JSON/EVTX | Native Windows Sysmon JSON | Multi-vendor heterogeneous | Node/Edge provenance graph | Raw PCAP / multi-host system dump |
| **Final Decision** | **SELECTED (Primary for Case 1)** | Discarded (Narrow kill chain) | Discarded (Out of scope - massive) | Discarded (Format mismatch) | Discarded (Out of scope - massive) |

---

## 4. In-Depth Selection Rationale: Why OTRF `empire_launcher_vbs` Fits Best

1. **Exact Scenario Fidelity for Case 1:**
   The agreed specification for Case 1 requires evaluating an initial access and execution chain involving phishing-delivered script droppers and obfuscated PowerShell execution. `empire_launcher_vbs` models an authentic attacker workflow where a VBS stager executes an obfuscated Base64-encoded PowerShell download cradle (`powershell.exe -NoP -sta -NonI -W Hidden -Enc ...`). This directly engages the analyst in unmasking malicious script parameters and tracking parent-child process anomalies (`wscript.exe` spawning `powershell.exe`).

2. **Strict Adherence to Bounded Data Constraints (100–500 Rows):**
   A core non-goal of this project is avoiding multi-gigabyte SIEM dumps that skew research findings toward query search mechanics rather than human-AI collaboration dynamics. The OTRF atomic log capture allows the threat analyst to extract the critical attack sequence and blend it with standard enterprise background noise (e.g., standard browser updates, benign administrative tasks) to produce an authentic, bounded 100–500 row dataset.

3. **LLM Context Window & Reproducibility (Condition B & Condition C):**
   In Condition B (AI-Only) and Condition C (Human+AI), logs are processed by LLM prompts. A bounded, structured JSON dataset prevents prompt truncation, reduces token expenditure, and ensures repeatable results across evaluation runs without silent context omission.

4. **Authoritative Ground-Truth Key (`case_01_truth.json`):**
   Because the OTRF dataset was recorded under controlled offensive testing conditions with PowerShell Empire, every malicious indicator (process IDs, parent GUIDs, encoded command-line hashes, network ports, and target URIs) is completely verified. This provides an uncompromising ground-truth baseline required to objectively score:
   - Precision, Recall, and F1 Score for IOC extraction.
   - Root-Cause Identification Accuracy (SEC-1).
   - Hallucination and Over-Reliance Detection (SEC-2 & SEC-3).

5. **Engineering & Sprint Velocity:**
   The pre-converted JSON/EVTX format integrates cleanly with the team's FastAPI backend service and SQLite database schemas, eliminating weeks of forensic data normalization that would have stalled Sprint 1 milestones.

---

## 5. Artifacts and Downstream Deliverables

- **Telemetry Source Archive:** OTRF `empire_launcher_vbs.zip`
- **Output Artifacts Generated in Sprint 1:**
  - `data/scenarios/case_01_telemetry.json` (Bounded 100–500 rows, Sysmon Event ID 1 & Event ID 3).
  - `data/scenarios/case_01_truth.json` (Authoritative ground-truth answer key with verified MITRE ATT&CK mapping, malicious IOCs, and benign enterprise artifacts).
- **Upstream Traceability:** Resolves Jira issue `SCRUM-114` under Epic `SCRUM-37` (Documentation).
