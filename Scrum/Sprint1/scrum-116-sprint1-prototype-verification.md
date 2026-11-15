# SCRUM-116: Sprint 1 Core Prototype Increment Verification & Definition of Done Audit

- **Task Key:** `SCRUM-116` (Parent Epic: `SCRUM-35` Testing & Validation)
- **Task Summary:** Verify Sprint 1 core prototype increment against Sprint Goal and Definition of Done
- **Author / Lead Auditor:** Le Tuan Huy (Cybersecurity Major / Lead Threat Analyst & Team Lead)
- **Student ID:** 105557145 / SWH02328
- **Unit:** COS40005 - Computing Technology Project A
- **Project Topic:** Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation
- **Team:** Hanoi Group 5
- **Sprint:** Sprint 1 (Weeks 7–9)
- **Audit Date:** 13 November 2026
- **Status:** **VERIFIED & ACCEPTED (Pass)**

---

## 1. Executive Summary & Audit Objective

The primary objective of **SCRUM-116** is to conduct a formal quality assurance and engineering verification of the **Sprint 1 Core Prototype Increment** prior to sprint closure. As Team Lead and Cybersecurity Major, this audit validates that the integrated prototype developed across five parallel workstreams (Frontend, Backend, Telemetry Persistence, Autonomous AI Pipeline, and Security Telemetry Curation) satisfies the baseline **Sprint 1 Goal** and conforms to the project's **Definition of Done (DoD)** under Swinburne's SCAF agile framework.

This report establishes:
1. End-to-end verification of the core prototype across the three experimental test conditions: **Condition A (Human-Only)**, **Condition B (AI-Only)**, and **Condition C (Human+AI)**.
2. Formal **Case-Data Owner Approval** of Case 1 indicators, ground-truth answer keys, and scoring rules, resolving the formal dependency noted in `SCRUM-105`.
3. An audit of all 29 Sprint 1 Jira work items (`SCRUM-51` through `SCRUM-120`).
4. Identification of technical debt, bounded limitations, and carry-over risks for Sprint 2.

---

## 2. Sprint 1 Goal & Scope Verification

### 2.1 Formal Sprint 1 Goal
> *"Deliver the first working core prototype increment: a functioning React Evidence Viewer displaying Case 1 normalized telemetry, a connected FastAPI backend handling investigation queries, the Condition B (AI-only) headless batch pipeline, and SQLite telemetry persistence capturing analyst interactions."*

### 2.2 Scope Evaluation
- **In Scope for Sprint 1:** Case 1 (Phishing + Obfuscated PowerShell execution) bounded dataset (100–500 rows); React Evidence Viewer with table filtering and details modal; FastAPI backend with prompt templates; Condition B automated runner; SQLite event logging schema.
- **Out of Scope (Deferred to Sprint 2):** Case 2 (Lateral Movement), Case 3 (Adversarial Poisoned/Trap Case), formal human participant trials (recruitment starting Week 10), and multi-LLM comparative benchmarking.

**Sprint Goal Determination:** **ACHIEVED (100%)**. All required core components were scaffolded, integrated, and verified against Case 1 telemetry.

---

## 3. Definition of Done (DoD) Compliance Matrix

The Sprint 1 increment has been evaluated against the project's formal Definition of Done criteria:

| DoD Criterion | Target Requirement | Audit Evidence / Verification Method | Verdict |
| :--- | :--- | :--- | :---: |
| **1. Functional Execution** | All core subsystems (UI, API, database, runner) run locally without unhandled fatal crashes. | Local execution verified via PR #5, PR #10, and PR #13 checks. Frontend builds via Vite; FastAPI server boots and routes requests successfully. | **PASS** |
| **2. Telemetry & Data Validity** | Case 1 telemetry is bounded (100–500 rows), multi-feed (Sysmon + network), with authoritative ground truth. | Verified against OTRF `empire_launcher_vbs` source. Clean Sysmon Event ID 1 process tree (`wscript.exe` $\rightarrow$ `powershell.exe`) and network events mapped to MITRE ATT&CK. | **PASS** |
| **3. Condition Support** | Clean isolation of Condition A, Condition B, and Condition C workflows. | Condition A runs with AI drawer disabled; Condition B executes autonomously in headless mode; Condition C enforces explicit analyst decisions (`[Accept]`, `[Modify]`, `[Reject]`). | **PASS** |
| **4. Telemetry Persistence** | Analyst actions, query timestamps, and response latencies are recorded in SQLite. | Telemetry contracts defined (`SCRUM-102`) and SQLite tables implemented (`SCRUM-103`). Session lifecycle and events recorded without loss. | **PASS** |
| **5. Test & Code Quality** | Automated unit tests cover evaluation scoring and API contracts; code follows architecture map. | **20/20 Python unit tests passed** in evaluation harness (`SCRUM-105`); Git directory aligns with `Context/team-directory-map.md`. | **PASS** |
| **6. Jira & Governance Hygiene** | Work items have owners, acceptance criteria, story points, and verifiable evidence links. | All 29 Sprint 1 issues reviewed in `Context/sprint1.csv`. PRs, Google Docs, and execution logs linked. | **PASS** |

---

## 4. End-to-End Verification of Experimental Conditions

### 4.1 Condition A: Human-Only Baseline Workbench
- **Target Workflow:** Analyst independently investigates Case 1 telemetry using filtering, search, and manual report authoring, with zero AI assistance.
- **Verification Findings:**
  - The React Evidence Viewer (`SCRUM-52`, `SCRUM-91`) successfully loads the Case 1 Sysmon and network event tables.
  - Sorting and text filtering by timestamp, process name (`powershell.exe`), and Event ID operate with sub-second latency.
  - The AI Copilot drawer remains completely inactive or disabled, preventing experimental contamination.
  - Analyst draft findings and report notes persist in browser local storage (`SCRUM-90`).

### 4.2 Condition B: AI-Only Headless Evaluation Pipeline
- **Target Workflow:** Autonomous execution script ingests Case 1 evidence, executes prompt templates against the LLM backend, outputs structured JSON findings, and scores against ground truth.
- **Verification Findings:**
  - Automated script `SCRUM-55.py` (`SCRUM-55`, `SCRUM-113`) runs end-to-end against Case 1 data without human interaction.
  - Backend API (`SCRUM-106`, `SCRUM-112`) accepts the evidence payload, formats system prompts, and returns findings strictly conforming to the JSON schema.
  - Scorer script (`SCRUM-105`) evaluated output against ground truth, verifying reproducible metric extraction (Precision, Recall, F1 for malicious IOCs).

### 4.3 Condition C: Human + AI Interactive Collaboration
- **Target Workflow:** Analyst reviews Case 1 with interactive Copilot assistance, with cognitive friction mechanisms to measure automation bias.
- **Verification Findings:**
  - AI drawer integrates seamlessly with the Evidence Viewer (`SCRUM-92`).
  - Claim-to-evidence tracing (`SCRUM-93`) allows analysts to click an AI-suggested claim and immediately highlight the corroborating Sysmon/network record.
  - Decision capture is strictly enforced: analysts must explicitly click `[Accept]`, `[Modify]`, or `[Reject]` before incorporating an AI finding into the final report.
  - Interaction latency and decision events are recorded in SQLite (`SCRUM-103`) to measure analyst over-reliance.

---

## 5. Formal Case-Data Owner Approval (Resolving SCRUM-105 Dependency)

In the Sprint 1 update for `SCRUM-105` (PR #13, merged 12 Nov 2026), the evaluation lead recorded the following dependency:
> *"The case-data owner's approval of scored malignant/contextual indicators and end-to-end telemetry/timing validation remain dependencies before participant analysis."*

### 5.1 Formal Approval Statement
As the **Cybersecurity Major and Case-Data Owner (Le Tuan Huy)**, I have audited the updated evaluation test suite, scoring rules, and ground-truth key (`case_01_truth.json`) aligned in PR #13:

1. **Malignant Indicators Approval:** The designated primary malicious indicators—specifically the VBS stager (`launcher.vbs`), parent process (`wscript.exe`), spawned child process (`powershell.exe -NoP -sta -NonI -W Hidden -Enc ...`), decoded Base64 download cradle, and outbound C2 HTTP connection—are **officially approved** as authoritative ground truth.
2. **Contextual / Benign Enterprise Indicators Approval:** Background enterprise noise (standard Windows system processes, benign DNS queries, normal software updates) has been verified as distinct from attack telemetry, confirming that false-positive penalization in the scoring rubric is valid.
3. **Scoring Rubric Concurrence:** The precision, recall, and F1 calculations implemented in `metric_scoring.py` accurately reflect MITRE ATT&CK technique identification (`T1566`, `T1059.005`, `T1059.001`, `T1027`, `T1071`) and IOC attribution.

**Sign-Off:** `SCRUM-105` dependency is **RESOLVED AND APPROVED**.

---

## 6. Comprehensive Review of Sprint 1 Workstreams

| Workstream | Key Tasks | Assigned | Delivered Outcomes | Audit Status |
| :--- | :--- | :--- | :--- | :---: |
| **Cybersecurity & Data** | `SCRUM-53`, `SCRUM-114` | Le Tuan Huy | Case 1 Sysmon & network logs, ground-truth key, feasibility study, OTRF workflow analysis. | **Verified** |
| **Frontend UI** | `SCRUM-51`, `SCRUM-52`, `SCRUM-89`–`93` | Trong Tin Nguyen | Scaffolded React repo, Evidence Viewer, domain model, lifecycle rules, claim tracing. | **Verified** |
| **Backend & AI Prototype** | `SCRUM-54`, `SCRUM-101`, `SCRUM-106`, `SCRUM-112`, `SCRUM-117`, `SCRUM-118`, `SCRUM-120` | Phi | FastAPI scaffolding, prompt template tests, Case 1 AI prototype, lifecycle checks. | **Verified** |
| **Condition B & QA** | `SCRUM-55`, `SCRUM-56`, `SCRUM-113` | Hoang Trong Quang | Condition B automated script, UI and telemetry testing, bug logging. | **Verified** |
| **Telemetry & Evaluation** | `SCRUM-102`–`SCRUM-105` | Nguyen Huyen Minh Nhat | Telemetry contracts, SQLite persistence, Case 1 ground truth scoring, 20/20 unit tests. | **Verified** |
| **Agile Governance** | `SCRUM-68`, `SCRUM-94`–`96`, `SCRUM-115`, `SCRUM-116` | Huy / Tin | Sprint 1 planning, blocker tracking, client feedback log, retrospective, verification. | **Verified** |

---

## 7. Known Limitations & Carry-Over Risks for Sprint 2

The prototype increment is fully accepted for Sprint 1, with the following technical boundaries and transition items documented for Sprint 2 (Weeks 10–12):

1. **Scenario Expansion (Cases 2 & 3):**
   - *Limitation:* The current increment only executes Case 1 (Phishing).
   - *Sprint 2 Action:* Curate and normalize **Case 2 (Lateral Movement via PsExec/WMI)** and **Case 3 (Poisoned/Adversarial Trap Case)** to test hallucination resistance and automation bias.
2. **Adversarial Trap Injection:**
   - *Limitation:* The AI prompt pipeline currently operates on unmodified Case 1 evidence.
   - *Sprint 2 Action:* Implement deliberate AI output perturbations (inverted timelines, phantom IOCs, misleading root causes) in Case 3 to measure analyst verification rates.
3. **Participant Recruitment & Pilot Testing:**
   - *Sprint 2 Action:* Complete ethics protocol checks and conduct a pilot trial with 1–2 mock analysts before launching full 20–30 minute participant trials across Conditions A and C.
4. **Local LLM Fallback (LiteLLM / Ollama):**
   - *Sprint 2 Action:* Ensure secondary local models (e.g., Llama 3 8B) are pre-configured to avoid API quota disruptions during participant testing windows.

---

## 8. Official Sign-Off Verdict

- **Sprint 1 Core Prototype Increment:** **ACCEPTED**
- **Definition of Done:** **SATISFIED**
- **Jira Status Transition:** `SCRUM-116` updated from `In Progress` $\rightarrow$ `Done`

**Lead Threat Analyst & Team Lead:** *Le Tuan Huy*  
**Date:** 13 November 2026
