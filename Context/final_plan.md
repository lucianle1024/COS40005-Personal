# Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation

*Consolidated Project Plan: replaces the problem statement, brief, proposal, specification and team plan*

## 1. Overview

**Project in one sentence:** Build an instrumented SOC (Security Operations Center) investigation workbench and use it to run a controlled study comparing Human-Only, AI-Only and Human+AI workflows for cybersecurity incident investigation.

**Core research question:** How do human-only, AI-only, and human–AI workflows compare in the speed, accuracy, and reliability of security operations centre (SOC) incident investigation, and how does AI assistance influence analysts’ reliance on correct and incorrect AI recommendations?

**Outcome:** A working human-in-the-loop prototype, plus an empirical comparison using measurable security-analysis outcomes, grounded in the NIST AI Risk Management Framework (AI RMF, Measure function).

**Source assignment:** the original topic text (`topic.txt`) is kept only as a reference and is not part of this plan.

## 2. Problem and Motivation

SOCs face high alert volumes, distributed environments and analyst fatigue. Analysts must correlate fragmented feeds (Windows Sysmon endpoint telemetry, Zeek network records, authentication logs) to build an attack narrative, which slows triage and makes reports inconsistent. Organizations are therefore adopting LLMs, but doing so introduces three failure modes that are not well quantified:

- **Hallucination and faulty root-cause reasoning.** Models invent plausible indicators of compromise (IOCs) such as phantom IPs, non-existent processes or altered command-line flags. They can also misattribute causality, for example treating legitimate admin work as malicious or missing the true attack vector.
- **Automation bias.** Fluent, confident AI output encourages tired or inexperienced analysts to accept recommendations without checking raw telemetry, so errors can enter the incident record.
- **No controlled benchmarks.** Existing work focuses on log-summarization benchmarks or isolated CTF tasks, not on human-in-the-loop dynamics. There is little rigorous data on the trade-offs between slow-but-grounded human work, fast-but-fragile autonomous AI, and collaboration that risks over-reliance.

**Why it matters:** without evaluation under controlled failure conditions, SOCs may close tickets faster while missing lateral movement, misreading kill chains or polluting threat-intelligence feeds with hallucinated artifacts. This project treats AI as something to be measured for safety and oversight, not only for efficiency.

## 3. Research Questions and Hypotheses

### Main research question

How do human-only, AI-only, and human–AI workflows compare in the speed, accuracy, and reliability of security operations centre (SOC) incident investigation, and how does AI assistance influence analysts’ reliance on correct and incorrect AI recommendations?

### Sub-questions

Work in progress.

### Working hypotheses

- H1: Human+AI is faster than Human-Only with comparable or better IOC F1 on the standard cases.
- H2: On the poisoned case, Human+AI over-reliance is non-trivial, and Human+AI accuracy can fall below Human-Only.
- H3: AI-Only is fastest but has the highest rate of silent hallucination.

## 4. Experimental Design

### 4.1 Conditions

| Condition | Workflow | Human / AI role |
| :-- | :-- | :-- |
| **A: Human-Only** | Analyst inspects raw JSON/CSV telemetry and drafts the report. | Manual baseline; no AI tools. |
| **B: AI-Only** | LLM ingests logs and produces a structured incident report via a scripted batch run. | No human intervention. |
| **C: Human+AI** | Analyst investigates using the AI Copilot (querying, timelines, MITRE mapping, recommendations). | Human-in-the-loop with explicit accept/modify/reject verification. |

### 4.2 Scenarios

Three bounded, pre-packaged datasets (100–500 rows each, JSON/CSV), each with a ground-truth key (verified IOCs, root cause, MITRE ATT&CK mapping):

- **Case 1: Phishing + obfuscated PowerShell execution** (Sysmon events plus Zeek network).
- **Case 2: Credential access and lateral movement** (Kerberoasting, credential dumping, RDP; security events plus authentication logs).
- **Case 3: Poisoned admin case.** Ambiguous IT administration activity combined with deliberate model failure modes to induce hallucinations and test over-reliance.

### 4.3 Failure injection

Case 3 contains planted AI traps such as hallucinated IPs, invalid root cause and inverted causality. The goal is to see whether analysts catch, modify or blindly adopt them. Traps are designed and documented in advance so each one can be scored as caught, modified or accepted.

### 4.4 Participants and counterbalancing

- **Cohort:** 10–18 analysts or relevant computing/security students, within-subjects design.
- **Counterbalancing:** a Latin Square rotation of case order and case-to-condition assignment limits learning and order effects.
- **Condition B** is run by script across all cases, so only A and C involve participants.
- **Design point to settle:** because traps matter most in Case 3, make sure Case 3 is seen under both A and C across the cohort (not always under C), so over-reliance can be compared against a no-AI baseline.

### 4.5 Instrumentation

- Background timers for Time-to-Triage and Time-to-Submission.
- Logging of every prompt sent, query frequency, clicks, edits and dwell time.
- Inline **\[Accept\] / \[Modify\] / \[Reject\]** controls beside each AI hypothesis and IOC to record verification behavior directly.
- Post-trial survey on usability and workload.

### 4.6 Reproducibility controls

Low sampling temperature, strict JSON schema validation, fixed prompt templates and fixed model versions for the study.

## 5. Scope

### In scope

- The SOC workbench, AI Copilot and orchestration service.
- Three standardized scenarios with ground-truth keys.
- Scripted AI-Only baseline across all cases.
- Counterbalanced user study and post-experiment statistical evaluation aligned with NIST AI RMF (Measure).

### Out of scope

- Live enterprise SIEM/EDR connectors (Splunk, Elastic, CrowdStrike).
- Live malware detonation or raw PCAP analysis.
- Automated containment or remediation (no firewall pushes or host isolation).
- Production identity/SSO. Participants are tracked with simple session IDs such as `analyst_01`.

## 6. System Design

### 6.1 Workbench features

- **Evidence Telemetry Viewer:** searchable, filterable multi-tab tables for Sysmon/Windows events, Zeek logs and authentication trails.
- **AI Copilot drawer:** one-click event summarization and attack timeline, natural-language Q&A for threat hunting over the current case, MITRE ATT&CK technique mapping, and remediation recommendations.
- **Structured Incident Report form:** Root Cause, MITRE technique IDs, extracted IOCs, Remediation Plan.

### 6.2 Technology stack

| Layer | Tool | Role |
| :-- | :-- | :-- |
| Frontend | React, Vite, Tailwind CSS, Shadcn UI | Multi-panel workbench, log tables, Copilot drawer, forms |
| Backend | FastAPI | Serves scenarios, proxies LLM calls, records telemetry |
| Structured output | `pydantic`, `instructor` | Enforces strict JSON schemas for automated IOC scoring |
| LLM orchestration | `litellm` (or native SDKs) | Unified routing to OpenAI, Anthropic, Gemini or local models |
| Local inference (optional) | `ollama` | Open-weight fallback (e.g. Llama 3) |
| Data processing | `pandas` | Cleans and standardizes log feeds |
| Threat intel | `mitreattack-python` | Verifies and maps ATT&CK techniques |
| Storage | SQLite (SQLAlchemy), JSONL | Trial telemetry, conditions, prompts, accept/reject actions |
| Metrics | `scikit-learn` | Precision, recall, F1 against ground truth |
| Statistics | `scipy`, `statsmodels` | t-tests, ANOVA |
| Visualization | `seaborn`, `matplotlib` | Box plots, error-rate and duration charts |

### 6.3 Suggested repository layout

```text
cyber-incident-eval/
├── README.md
├── docker-compose.yml          # optional
├── frontend/                   # React app
│   └── src/
│       ├── components/         # EvidenceViewer, CopilotDrawer, ActionToggle,
│       │                       # IncidentReportForm, TimerBanner
│       ├── views/              # OnboardingView, WorkbenchView, PostSurveyView
│       └── services/           # api.js, telemetry.js
├── backend/                    # FastAPI app
│   ├── main.py
│   ├── core/                   # config.py, database.py
│   ├── api/                    # routes_scenarios, routes_copilot, routes_telemetry
│   ├── schemas/                # copilot, reports, telemetry (Pydantic)
│   └── services/               # llm_service, prompt_templates, scenario_loader
├── data/
│   ├── scenarios/              # case_01_phishing, case_02_lateral_movement,
│   │                           # case_03_poisoned_admin
│   └── ground_truth/           # case_0X_truth.json
├── evaluation/                 # run_ai_only_trials.py, calculate_metrics.py,
│                               # stats_analysis.py, generate_plots.py
└── storage/                    # experiment_trials.db
```

## 7. Evaluation Plan

### 7.1 Metrics

| Metric | Definition |
| :-- | :-- |
| **Efficiency** | Total duration per case, Time-to-Triage, Time-to-Submission, and time spent verifying raw telemetry. |
| **Detection quality** | Precision, recall and F1 of extracted IOCs against ground truth; root-cause classification accuracy. |
| **Hallucination frequency** | Rate of hallucinated IOCs (IPs, process names, accounts) and invalid causal chains produced by the LLM. |
| **Over-reliance score** | Proportion of injected AI errors accepted verbatim into the final analyst report. Accept/Modify/Reject rates provide the finer breakdown. |

### 7.2 Statistical methods

Paired t-tests and ANOVA across conditions for duration, hallucination and over-reliance, with within-subjects counterbalancing accounted for. With a small cohort (10–18), report effect sizes and confidence intervals alongside p-values and state the power limitation openly.

### 7.3 NIST AI RMF alignment

Map each metric to the Measure function (for example, hallucination rate to validity and reliability, over-reliance to human-AI oversight and trust) and summarize the findings against it in the final report.

## 8. Deliverables

1. **Interactive SOC Workbench** logging full user telemetry and response times.
2. **AI Copilot and orchestration service** with schema-enforced outputs and MITRE integration.
3. **Scenario datasets and ground-truth keys** for Cases 1–3.
4. **Evaluation engine and final research report** with metrics scripts, statistical results, plots and NIST AI RMF synthesis.
5. **Course deliverables:** Project Charter, Research Report, Architecture Baseline and Risk Assessment, Sprint Retrospectives, video demo, final presentation and GitHub handover documentation.

**Success criteria:** a reproducible, fully functional testbed; quantified evidence on whether collaboration improves speed and accuracy versus the human baseline; and baseline measurements of hallucination and over-reliance for AI use in cyber operations.

## 9. Team and Responsibilities

| Role | Owner focus | Main responsibilities | Can start with |
| :-- | :-- | :-- | :-- |
| **Full-Stack Engineer** (Software Dev) | App architecture, React, FastAPI | Scaffold both apps; build Evidence Viewer, Copilot Drawer, Report Form; API routes and SQLite schema; React telemetry tracking | Mock JSON data |
| **AI Copilot Lead** (AI Major 1) | LLM orchestration, prompts | Integrate LLM APIs; prompt templates for summarization and Q\&A; context-window management; strict JSON outputs | Notebook prototypes on sample logs |
| **Autonomous AI and Traps Lead** (AI Major 2) | Condition B, failure injection | AI-only batch script; design and document the Case 3 traps; baseline hallucination benchmarking; automation-bias literature | Adversarial prompting and the pipeline script |
| **Cybersecurity Lead** (Security Major) | Datasets, ground truth, realism | Source or synthesize Cases 1–3; map behavior to ATT\&CK; write ground-truth keys; Sigma rules and open datasets (Splunk BOTS, Mordor) | Generating logs and threat models |
| **Data Science Lead** (Data Science Major) | Telemetry, metrics, statistics | Telemetry data structure; scoring scripts; final statistics and plots; NIST AI RMF Measure research; participant counterbalancing schedule | Synthetic output data |

**Team Leader:** the original team plan refers to a Team Leader without assigning one of the five roles. The plan assumes the Cybersecurity Lead takes this on (GitHub, Jira, Drive setup and project coordination). Confirm or reassign.

**Cross-team dependencies:** ground-truth keys (Security) gate scoring scripts (Data Science) and trap design (AI 2); JSON schemas (AI 1) gate the report form and API (Software Dev); the telemetry schema (Data Science) gates the backend database (Software Dev).

## 10. Timeline (13 Weeks)

This follows the team plan's 13-week structure, which fits the course. The earlier proposal's 10-week schedule is retired. If the course is actually 10 weeks, Phases 1–3 would need compressing.

| Weeks | Phase | Key activities | Deliverable |
| :-- | :-- | :-- | :-- |
| 1–2 | **1. Discovery and definition** | GitHub, Jira, Drive setup; lock scope, conditions and sub-questions; identify API limits and model sizing | Project Charter |
| 3–4 | **2. Research foundation** | Dataset survey and ATT&CK mapping; literature on hallucination and automation bias; statistical methodology | Formal Research Report |
| 5–6 | **3. Requirements and architecture** | UI requirements; LLM routing and JSON schemas; telemetry database schema | Architecture baseline and Risk Assessment |
| 7–9 | **4. Sprint 1: core prototype** | Scaffold apps and Evidence Viewer; Case 1 logs and ground truth; Q&A prompt refinement; AI-only script v1; telemetry parsing scripts | First working increment and Sprint 1 Retrospective |
| 10–12 | **5. Sprint 2: integration and execution** | Cases 2 and 3; inject traps; pilot test, then run participant trials (A and C) and Condition B batches; compute metrics and statistics | Finished application, experiment data, Sprint 2 Retrospective |
| 13 | **6. Presentation and closure** | Evaluation slides and plots; video demo showing the UI and traps; peer reviews; handover docs | Final presentation and handover |

**Practical note:** participant recruitment and ethics or consent requirements should start by Week 5 so trials can begin in Week 10. Run a short pilot with one or two people first to catch workbench and protocol issues.

## 11. Risks and Mitigations

| Risk | Impact | Likelihood | Mitigation |
| :-- | :-- | :-- | :-- |
| LLM output non-determinism | High | Medium | Low temperature, strict schema validation, fixed model versions, repeated AI-only runs |
| Participant learning effect | Medium | High | Latin Square rotation of cases and conditions |
| API cost or rate limits | Medium | Low | Fall back to local quantized models via Ollama through LiteLLM |
| Scope creep (live SIEM, malware) | High | Medium | Static pre-packaged datasets only; out-of-scope list enforced |
| Small sample size limits statistical power | Medium | High | Report effect sizes and confidence intervals; recruit toward the upper end of 10–18 |
| Ground-truth errors or ambiguous traps | High | Medium | Peer review of keys by a second team member; pilot before the main study |
| Recruitment or scheduling delays | Medium | Medium | Begin recruitment early; allow a buffer in Weeks 10–12 |
| Integration slippage across five parallel workstreams | Medium | Medium | Mock data and agreed schemas early; sprint retrospectives |

## 12. Open Items

- Confirm the 13-week timeline against the course calendar.
- Confirm the Team Leader assignment.
- Finalize sub-questions and hypotheses (Section 3).
- Decide how Case 3 is distributed across Conditions A and C (Section 4.4).
- Confirm ethics, consent and participant data handling requirements with the course.
