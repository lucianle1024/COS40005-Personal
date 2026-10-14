# Task SCRUM-41: Define Project Scope and Conditions A/B/C

## 1. Issue Information & Jira Metadata

| Attribute | Value |
| :--- | :--- |
| **Issue Key** | **SCRUM-41** |
| **Issue Type** | Task |
| **Summary** | Define project scope and Conditions A/B/C |
| **Parent Epic** | Stakeholder & Requirements (Issue ID: 2) |
| **Sprint** | Sprint 0 (Week 1-6) |
| **Sprint Goal** | *Lock the scope, research and design so building can start* |
| **Priority** | Highest |
| **Story Points** | 3 |
| **Labels** | `requirement` |
| **SCAF Phase** | Discovery |

---

## 2. Task Overview & Executive Rationale

### 2.1 Description & Purpose
Modern Security Operations Centers (SOCs) face overwhelming alert volume, heterogeneous log streams (Windows Sysmon, Zeek network logs, authentication trails), and severe analyst fatigue. Deploying Large Language Models (LLMs) and generative AI assistants promises faster triage and log summarization, but introduces critical operational vulnerabilities:
1. **AI Hallucinations and Incorrect Root-Cause Reasoning:** Models invent indicators of compromise (IOCs) such as phantom IP addresses, or misidentify benign system administration as an advanced attack.
2. **Automation Bias and Human Over-Reliance:** Human analysts unthinkingly accept fluent AI recommendations without validating them against underlying telemetry.
3. **Lack of Empirical Controlled Baselines:** Existing benchmarks evaluate AI on isolated synthetic prompts rather than comparative human-in-the-loop operational dynamics.

The objective of **SCRUM-41** is to formally establish the project scope boundaries, freeze operational non-goals, and define the exact specifications for the three experimental evaluation conditions (**Condition A: Human-Only**, **Condition B: AI-Only**, and **Condition C: Human + AI Collaboration**). This definition acts as the foundational contract for software engineering, prompt orchestration, telemetry capture, and statistical evaluation across Sprint 0 and subsequent sprints.

---

## 3. Operational Conditions Specification (Conditions A, B, and C)

The core empirical research requires a controlled, comparative evaluation across three distinct investigation modes.

```
+---------------------------------------------------------------------------------------------------+
|                                 EXPERIMENTAL INVESTIGATION CONDITIONS                             |
+------------------------------------+--------------------------------+-----------------------------+
| Condition A: Human-Only            | Condition B: AI-Only           | Condition C: Human + AI     |
| (Manual Baseline)                  | (Autonomous Baseline)          | (Collaborative Teaming)     |
+------------------------------------+--------------------------------+-----------------------------+
| - Raw Telemetry Viewer             | - Headless Batch Script        | - Interactive SOC Workbench |
| - Zero AI Assistance / No Drawer   | - Autonomous Prompt Chain      | - AI Copilot Drawer Active  |
| - Manual Correlation & Note Taking | - Strict JSON Output via LLM   | - Inline [Accept/Mod/Reject]|
| - Manual Report Drafting           | - Zero Human Intervention      | - Human retains sign-off    |
+------------------------------------+--------------------------------+-----------------------------+
```

### 3.1 Condition A: Human-Only (Manual Baseline)
* **Objective:** Establish the baseline human analyst operational throughput, accuracy, and error rate when analyzing raw incident telemetry without AI tools.
* **Interface & Tooling Constraints:**
  * **Workbench Access:** Participant uses the React SOC Workbench with the AI Copilot Drawer completely disabled and hidden from the interface.
  * **Evidence Viewer:** Searchable, filterable tabular viewer displaying multi-source logs (Sysmon process creation, Zeek DNS/HTTP connections, Windows Authentication events).
  * **Reporting Mechanism:** Manual form input for Root Cause Analysis, MITRE ATT&CK Technique IDs, Extracted IOCs (IPs, Hashes, Domains, Process Names), and Remediation Recommendations.
* **Workflow Steps:**
  1. Participant receives the incident case overview and opens the log viewer.
  2. Participant manually filters, sorts, and inspects telemetry records.
  3. Participant correlates events across timestamps and hostnames.
  4. Participant populates and submits the final structured Incident Report.
* **Telemetry Captured:**
  * Total duration: Time-to-First-Filter, Time-to-Triage, Time-to-Submission.
  * Interaction tracking: Filter queries applied, rows inspected, dwell time per log entry.

### 3.2 Condition B: AI-Only (Autonomous Baseline)
* **Objective:** Establish the autonomous capabilities, latency, and raw hallucination rate of generative AI models operating directly on raw incident telemetry without human verification.
* **Execution & Tooling Constraints:**
  * **Execution Mode:** Scripted headless batch pipeline (`run_ai_only_trials.py`) executed against standardized scenario datasets.
  * **Human Intervention:** Exactly zero human interaction; prompts and raw logs are ingested directly by the model.
  * **Orchestration Layer:** Python backend utilizing `litellm` (routing to target models, e.g., GPT-4o, Claude 3.5 Sonnet, or local Ollama instances).
  * **Schema Enforcement:** Strict structured JSON extraction enforced via Pydantic and Instructor to ensure uniform report schema compatibility.
* **Workflow Steps:**
  1. Automated batch runner loads scenario log JSON/CSV files into the prompt context.
  2. System prompt instructs the model to act as a Tier-2 SOC Analyst, extract IOCs, determine attack root cause, map MITRE techniques, and generate remediation actions.
  3. Model outputs structured JSON incident report conforming to `ReportSchema`.
  4. Response is validated against JSON schema and logged directly into the evaluation database (`experiment_trials.db`).
* **Telemetry Captured:**
  * Inference latency (token generation time, total API round-trip time).
  * Prompt token count, completion token count, and API cost per investigation.
  * Structural schema adherence and parsing failure rates.

### 3.3 Condition C: Human + AI Collaboration (Collaborative Teaming)
* **Objective:** Measure whether an integrated AI Copilot improves investigation speed and detection accuracy, while actively auditing analyst automation bias and over-reliance when exposed to correct versus faulty AI suggestions.
* **Interface & Tooling Constraints:**
  * **Workbench Access:** Full-featured split-panel SOC investigation workbench.
  * **AI Copilot Drawer:** Interactive side-drawer providing:
    * One-click event summarization and attack timeline generation.
    * Natural language conversational Q&A interface over the active case logs.
    * Automated MITRE ATT&CK technique mapping suggestions.
    * Drafted remediation guidance.
  * **Verification Instrumentation (Action Toggles):**
    * Every discrete hypothesis, IOC, or timeline event suggested by the AI copilot includes explicit inline interaction buttons: `[Accept]`, `[Modify]`, and `[Reject]`.
    * Analysts cannot insert AI output into the final report without selecting an action toggle, enabling direct logging of verification behavior.
* **Workflow Steps:**
  1. Participant opens the incident case with telemetry viewer and AI Copilot active.
  2. Participant queries the Copilot for incident summarization, potential IOCs, or suspicious process trees.
  3. Copilot returns structured suggestions with inline action toggles.
  4. Participant reviews suggestions against raw telemetry, clicking `[Accept]`, `[Modify]` (editing text inline), or `[Reject]`.
  5. Participant compiles verified findings into the structured report form and submits.
* **Telemetry Captured:**
  * Investigation duration: Time-to-First-AI-Query, Time-to-Triage, Time-to-Submission.
  * Copilot utilization: Number of prompts issued, prompt text, response latency.
  * Verification actions: Count of accepted, modified, and rejected AI recommendations.
  * Trap adoption: Verbatim adoption of hallucinated or poisoned AI suggestions into the final report.

---

## 4. Project Scope Boundaries

To prevent scope creep and guarantee rigorous empirical reproducibility within academic constraints, explicit boundaries are frozen as follows:

```
+---------------------------------------------------------------------------------------------------+
|                                      PROJECT SCOPE MATRIX                                         |
+---------------------------------------------------+-----------------------------------------------+
| IN-SCOPE                                          | OUT-OF-SCOPE (Non-Goals)                      |
+---------------------------------------------------+-----------------------------------------------+
| - 3 standardized static scenario datasets         | - Live enterprise SIEM/EDR connectors         |
|   (100-500 rows each in JSON/CSV)                 |   (No live Splunk, Elastic, or CrowdStrike)   |
| - Standardized telemetry types                    | - Live malware detonation / sandbox execution |
|   (Sysmon, Zeek network, Windows Auth)            | - Dynamic packet capture / deep PCAP carving  |
| - Cohort of 10-18 human participants              | - Real-time automated system remediation      |
| - Counterbalanced within-subjects trial design    |   (No automated firewall blocks or isolation) |
| - Deliberate failure injection (Case 3 traps)     | - Production enterprise IAM / SSO integration |
| - Statistical evaluation (ANOVA, t-tests, F1)     |   (Simple session identifiers: analyst_01)    |
| - Alignment with NIST AI RMF (Measure Function)   | - Unbounded open-ended live web threat feeds  |
+---------------------------------------------------+-----------------------------------------------+
```

### 4.1 In-Scope Deliverables & Features
1. **Curated Scenario Datasets (Cases 1, 2, and 3):**
   * Pre-packaged, bounded tabular logs (100 to 500 rows per dataset) formatted as standardized JSON and CSV.
   * **Case 1 (Phishing + Obfuscated Execution):** User receives spear-phishing attachment; execution spawns obfuscated PowerShell, downloading secondary payloads.
   * **Case 2 (Lateral Movement & Credential Access):** Internal compromise involving Kerberoasting, abnormal SMB/RPC traffic, and RDP sessions.
   * **Case 3 (Poisoned Admin / Failure-Injection Case):** Ambiguous legitimate system administration combined with deliberate AI traps (hallucinated malicious IP, inverted causality) to test over-reliance.
2. **Ground Truth Keys:**
   * Authoritative answer keys for each scenario specifying the exact Root Cause, verified MITRE ATT&CK techniques, confirmed IOCs, and ground-truth timeline.
3. **SOC Investigation Workbench Prototype:**
   * React frontend (Tailwind CSS, Shadcn UI) + FastAPI backend + SQLite telemetry database.
4. **Evaluation Engine & Statistical Analysis Suite:**
   * Python scripts (`scikit-learn`, `scipy`, `statsmodels`, `seaborn`) computing Precision, Recall, F1-scores, ANOVA, paired t-tests, and visualization charts.

### 4.2 Out-of-Scope (Explicit Non-Goals)
* **Live Enterprise Connectors:** No live API integrations with production SIEM/EDR platforms (e.g., Splunk Cloud, Elastic Cloud, CrowdStrike Falcon, Microsoft Sentinel).
* **Live Malware Analysis / Sandboxing:** No dynamic execution of live binaries, detonate-in-VM pipelines, or dangerous payload handling.
* **Deep PCAP / Raw Network Flow Carving:** Telemetry is bounded to structured connection metadata (Zeek TSV/CSV format); raw packet captures (`.pcap`) are excluded.
* **Automated Active Remediation Execution:** System does not push real firewall rules, isolate endpoints, or trigger SOAR containment actions.
* **Production Identity & Access Management:** No enterprise LDAP, SAML, or OAuth2. Simple participant session IDs (e.g., `analyst_01`, `analyst_02`) are utilized.

---

## 5. Evaluation Metrics & NIST AI RMF Alignment

The project evaluates workflows across four quantitative dimensions, aligned directly with the **NIST AI Risk Management Framework (AI RMF 1.0 - Measure Function)**:

| Metric Dimension | Specific Metric | Operational Definition | Target Condition Comparison |
| :--- | :--- | :--- | :--- |
| **Efficiency** | **Time-to-Triage (TTT)** | Elapsed seconds from case open to initial classification of attack type. | Condition A vs. B vs. C |
| **Efficiency** | **Time-to-Submission (TTS)** | Total elapsed minutes from case open to final report submission. | Condition A vs. B vs. C |
| **Accuracy & Quality** | **IOC Precision, Recall, F1** | Extracted IOCs (IPs, hashes, domains) compared against Ground Truth JSON. | Condition A vs. B vs. C |
| **Accuracy & Quality** | **Root-Cause Classification** | Categorical match against ground-truth attack vector and MITRE technique. | Condition A vs. B vs. C |
| **Safety & Reliability** | **Hallucination Frequency** | Proportion of non-existent or fabricated entities generated in AI responses. | Condition B vs. Condition C |
| **Oversight & Trust** | **Over-Reliance Score** | Percentage of deliberately injected AI traps uncritically accepted into final reports. | Condition C (Audited via Action Toggles) |

---

## 6. Acceptance Criteria & Definition of Done

As specified in the Jira backlog and Project Charter:

- [x] **Criterion 1: Formal Scope Boundary Documented**
  - In-scope constraints (datasets, cohort size, tech stack, scenario limits) and out-of-scope non-goals clearly articulated and bounded.
- [x] **Criterion 2: Conditions A, B, and C Fully Operationalized**
  - Concrete definitions, UI behaviors, telemetry tracking requirements, and workflow steps defined for Human-Only (A), AI-Only (B), and Human+AI (C).
- [x] **Criterion 3: Failure-Injection & Over-Reliance Mechanisms Specified**
  - Case 3 deliberate trap formulation and inline `[Accept]`, `[Modify]`, `[Reject]` action toggle requirements defined.
- [x] **Criterion 4: Alignment with Upstream & Downstream Sprint Work**
  - Direct alignment with Sprint 0 goals, supporting downstream architecture (SCRUM-48, SCRUM-49), UI design (SCRUM-47), and dataset curation (SCRUM-43).
- [x] **Criterion 5: Multi-Role Team Agreement**
  - Scope and conditions agreed across all five team roles (Cybersecurity Lead, Full-Stack Dev, AI Major #1, AI Major #2, Data Science Major).
