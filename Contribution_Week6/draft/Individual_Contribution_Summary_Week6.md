# Individual Contribution Summary

- **Unit Code:** COS40005
- **Unit Name:** Computing Technology Project A
- **Submission Date:** 25 October 2026
- **Contribution For:** Sprint 0 (Weeks 1–6): Research & Architecture Foundation
- **Student Name:** Le Tuan Huy
- **Student ID:** 105557145 / SWH02328
- **Project Role:** Cybersecurity Major / Lead Threat Analyst & Team Lead
- **Domain Focus:** Datasets, Ground Truth & Realism (Cases 1 to 3), ATT&CK Mapping, and Analyst Reliance on AI Output
- **Project Topic:** Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation
- **Industry Mentor / Client:** Robert Leyba (ISC2 Vietnam Chapter)
- **Team:** Hanoi Group 5

---

## 1. Contribution Evidence and Impact

During Sprint 0 (Weeks 1–6), my primary focus as the Cybersecurity Major and Team Lead was to establish the empirical grounding, security telemetry schemas, MITRE ATT&CK mapping, and operational test conditions, while ensuring robust agile project governance across GitHub and Jira.

All individual contributions below are presented using the **STAR** (Situation, Task, Action, Result) methodology and are supported by verified repository artifacts and Jira sprint records.

---

### Contribution 1: SOC Dataset Sourcing, Multi-Feed Normalization, and Ground-Truth Formulation
- **Jira Issue:** `SCRUM-43` (Parent Epic: Research) — Story Points: 5
- **Assignment Type:** Assigned to Cybersecurity Major (Le Tuan Huy)
- **Time Allocated / Spent:** 22 Hours
- **Status:** Completed within agreed Sprint 0 timeframe
- **Evidence References:** 
  - Jira Issue Specification: [`Scrum/SCRUM-43.md`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/SCRUM-43.md)
  - Ground-Truth JSON & Telemetry Schema Specifications in [`Scrum/SCRUM-43.md#L140-L215`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/SCRUM-43.md)
  - SCAF Backlog: [`Scrum/COS40005 - Backlog - Jira.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/COS40005%20-%20Backlog%20-%20Jira.pdf)

#### STAR Breakdown
- **Situation (S):**  
  Evaluating Human-AI collaboration during Security Operations Center (SOC) triage requires authentic, multi-source enterprise telemetry rather than synthetic, isolated log snippets. However, raw enterprise telemetry dumps (such as gigabyte-scale Splunk BOTS or HELK datasets) easily exceed LLM context windows and induce severe analyst fatigue in timed 20–30 minute human trial sessions.
- **Task (T):**  
  Source authentic enterprise security logs, design bounded (100–500 rows) realistic telemetry specifications for the project's standardized investigation scenarios (Case 1: Phishing/PowerShell, Case 2: Lateral Movement, Case 3: Poisoned/Trap Case), standardize multi-feed schemas across endpoint and network layers, map all malicious tradecraft to official MITRE ATT&CK techniques, and establish authoritative ground-truth schemas.
- **Action (A):**  
  - Evaluated public telemetry sources from Splunk BOTS (v1, v2, v3), the Mordor Project, and EVTX-ATTACK-SAMPLES.
  - Formulated the bounded 100–500 row dataset architecture for Case 1 (Spearphishing `WINWORD.EXE` $\rightarrow$ Obfuscated PowerShell download cradle $\rightarrow$ Outbound C2 communication).
  - Standardized multi-feed schemas: endpoint logs (Sysmon Event ID 1 in structured JSON with process tree hierarchy and SHA256 hashes) and network traffic (Zeek `dns.log` and `http.log` in normalized CSV), maintaining timestamp and host coherence.
  - Systematically mapped attack techniques to the official MITRE ATT&CK Enterprise Matrix (`T1566.001`, `T1204.002`, `T1059.001`, `T1027`, `T1071.001`), verified against ATT&CK definitions.
  - Specified authoritative ground-truth JSON schemas in `SCRUM-43.md` detailing root cause, confirmed malicious IOCs, benign enterprise noise artifacts, and remediation playbooks.
- **Result (R):**  
  Delivered complete, verified attack scenario specifications and ground-truth schemas. This unblocked the Backend Lead (Phi) to design FastAPI prompt schemas and provided the Statistics Lead (Nhat) with the ground-truth structure needed to formulate precision, recall, and F1 metrics.

---

### Contribution 2: Definition of Project Scope, Non-Goals, and Experimental Conditions A/B/C
- **Jira Issue:** `SCRUM-41` (Parent Epic: Stakeholder & Requirements) — Story Points: 3
- **Assignment Type:** Lead Requirements Author (Le Tuan Huy)
- **Time Allocated / Spent:** 14 Hours
- **Status:** Completed within agreed Sprint 0 timeframe
- **Evidence References:** 
  - Jira Issue Specification: [`Scrum/SCRUM-41.md`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/SCRUM-41.md)
  - Project Master Plan: [`Context/final_plan.md`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Context/final_plan.md)
  - Week 4 Research Report: [`Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf)

#### STAR Breakdown
- **Situation (S):**  
  Without clearly bounded operational conditions, comparing human analysts against AI models produces confounding variables. The team needed a rigorous, controlled experiment design to measure both investigation efficiency and cognitive failure modes (automation bias and hallucination).
- **Task (T):**  
  Formally define the project scope boundaries, freeze non-goals (e.g., no live payload detonation, bounded 100–500 row logs), and establish the operational specifications for three distinct evaluation modes: Condition A (Human-Only), Condition B (AI-Only), and Condition C (Human+AI).
- **Action (A):**  
  - Formulated the exact requirements for:
    - **Condition A (Human-Only):** React Workbench with the AI drawer completely disabled; manual filtering and manual reporting.
    - **Condition B (AI-Only):** Headless, autonomous batch pipeline querying LLMs with strict JSON schemas, measuring raw error rates with zero human correction.
    - **Condition C (Human+AI):** Interactive workbench with AI Copilot drawer providing interactive recommendations, requiring explicit analyst actions (`[Accept]`, `[Modify]`, or `[Reject]`) to isolate automation bias.
  - Formulated testable research hypotheses ($H_1, H_2, H_3$) aligned with the NIST AI Risk Management Framework (Measure function).
- **Result (R):**  
  Provided the binding specification for UI mockups (Tin) and the 10-table SQLite telemetry schema (Nhat). The design was reviewed and approved without revision by our industry mentor Robert Leyba during the 20 October meeting.

---

### Contribution 3: Project Repository Infrastructure, Evidence Policy, and Agile Leadership
- **Jira Issue:** `SCRUM-40` (Parent Epic: Documentation) — Story Points: 2
- **Assignment Type:** Team Lead (Le Tuan Huy)
- **Time Allocated / Spent:** 16 Hours
- **Status:** Completed within agreed Sprint 0 timeframe
- **Evidence References:** 
  - Jira Issue: `SCRUM-40` in [`Scrum/COS40005 - Backlog - Jira.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/COS40005%20-%20Backlog%20-%20Jira.pdf)
  - GitHub Repository: [https://github.com/lucianle1024/COS40005](https://github.com/lucianle1024/COS40005)
  - Governance Documentation: [`Scrum/github_and_jira.md`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/github_and_jira.md), `CONTRIBUTING.md`, `EVIDENCE_POLICY.md`
  - Meeting Minutes: [`Contribution_Week6/2026-10-20-Meeting-Notes.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Contribution_Week6/2026-10-20-Meeting-Notes.pdf)

#### STAR Breakdown
- **Situation (S):**  
  Cross-functional projects combining cybersecurity analysis, frontend UI, backend API routing, and empirical statistics face high risks of workflow fragmentation, uneven Git practices, and untracked evidence.
- **Task (T):**  
  Establish the project governance framework, initialize the GitHub repository structure conforming to Swinburne SCAF standards, construct the Jira sprint backlog, and guide team delivery through Sprint 0.
- **Action (A):**  
  - Structured the GitHub repository into dedicated directories (`src/`, `data/`, `docs/`, `research/`, `evidence/`, `ai-usage/`).
  - Drafted `EVIDENCE_POLICY.md` and `CONTRIBUTING.md` setting standards for commit messages, PR reviews, and AI usage logging.
  - Configured the Jira Scrum backlog with 10 epics and 11 Sprint 0 work items (`SCRUM-40` through `SCRUM-50`), setting story points, priorities, and acceptance criteria.
  - Coordinated sprint progress, led internal syncs, and prepared the agenda for mentor sessions.
- **Result (R):**  
  Secured an **86/100 GREEN** rating on the formal Week 4 mentor scorecard from Robert Leyba (ISC2 Vietnam), who commended our professional engineering discipline and thorough preparation.

---

### Contribution 4: Cybersecurity Domain Research, Sub-Questions (SEC-1 to SEC-3), and Report Synthesis
- **Jira Issues:** `SCRUM-46` (Submit formal Research Report) & `SCRUM-67` (Formulate Role Research Questions) — Story Points: 3
- **Assignment Type:** Cybersecurity Lead (Le Tuan Huy)
- **Time Allocated / Spent:** 10 Hours
- **Status:** Completed and submitted on schedule
- **Evidence References:** 
  - Jira Issue `SCRUM-46`: [`Scrum/COS40005 - Backlog - Jira.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/COS40005%20-%20Backlog%20-%20Jira.pdf)
  - Jira Task `SCRUM-67`: [`Research/SCRUM-67_Research_Questions.docx`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research/SCRUM-67_Research_Questions.docx)
  - Research Synthesis & Sub-Questions: [`Research/cybersecurity_research_questions.md`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research/cybersecurity_research_questions.md)
  - Final Report PDF: [`Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf)

#### STAR Breakdown
- **Situation (S):**  
  Evaluating human-AI teaming in incident triage required moving beyond generic AI literature to define concrete, measurable cybersecurity research questions grounded in empirical literature on alert fatigue, LLM hallucination, and automation bias.
- **Task (T):**  
  Author the Week 4 Cybersecurity Research Report, formulate formal role sub-questions (SEC-1, SEC-2, SEC-3) for the consolidated project plan (`SCRUM-67`), and establish explicit "Evidence Limits" to separate peer-reviewed empirical facts from our testable capstone hypotheses.
- **Action (A):**  
  - Formulated and mapped three targeted sub-questions directly to our experimental scenarios:
    - **SEC-1 (Workflow Comparison):** Comparing Condition A, B, and C on root-cause accuracy and IOC extraction across standard Cases 1–2 vs. poisoned Case 3.
    - **SEC-2 (Error Acceptance Dynamics):** Investigating whether analysts are more likely to accept fabricated IOCs (phantom IPs) versus inverted root-cause narratives into final reports.
    - **SEC-3 (Adversarial Susceptibility):** Measuring changes in analyst reliance when evaluating ambiguous administrative behavior (Living-off-the-Land tradecraft) vs. genuine attacks.
  - Defined explicit **Evidence Limits** to ensure scientific rigor (e.g., acknowledging that while automation bias is proven in aviation/decision-aids by Parasuraman & Manzey, its prevalence in LLM SOC triage is the untested gap our study investigates).
  - Derived core design principles from security literature, proposing the **"Skeptical Copilot"** countermeasure (presenting counterfactual hypotheses to introduce cognitive friction against complacency) and enforcing read-only least privilege (Saltzer & Schroeder, 1975).
- **Result (R):**  
  Delivered a comprehensive IEEE-formatted Research Report and finalized `SCRUM-67` research sub-questions, providing the theoretical and operational foundation for our evaluation methodology and test scenarios.

---

### Summary of Effort and Project Hours

| Work Item / Jira Task | Scope / Area | Story Points | Hours Invested |
| :--- | :--- | :---: | :---: |
| **SCRUM-43** | SOC Dataset Curation, Multi-Feed Normalization & MITRE ATT&CK Mapping | 5 | ~7-10 Hours |
| **SCRUM-41** | Scope Definition, Non-Goals & Conditions A/B/C Specifications | 3 | ~7-10 Hours |
| **SCRUM-40** | GitHub & Jira Governance, Repository Architecture & Sprint Leadership | 2 | ~7-10 Hours |
| **SCRUM-46 / 67** | Cybersecurity Research Report, Sub-Questions (SEC-1–3) & Literature Matrix | 3 | ~7-10 Hours |
| **Total Effort** | **Sprint 0 Cumulative Individual Contribution** | **13 SP** | **~30 Hours** *(Note: This is the estimated actual hours count, not counted by total days)* |

---

## 2. Teamwork, Communication and Professional Practice

Throughout Sprint 0, I actively maintained professional standards in teamwork, client engagement, and cross-functional leadership:

### Meeting Participation and Stakeholder Engagement
- Maintained **100% attendance** across all scheduled team standups and supervisor/mentor meetings.
- **Client / Mentor Review (20 October 2026):** Led the formal Sprint 0 review with our industry mentor, Robert Leyba (ISC2 Vietnam Chapter). Prepared the agenda, shared screen to demonstrate our live Jira roadmap and Git architecture, and facilitated discussion across all technical domains. Meeting minutes and action items were promptly drafted and distributed in [`Contribution_Week6/2026-10-20-Meeting-Notes.pdf`](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Contribution_Week6/2026-10-20-Meeting-Notes.pdf).

### Cross-Functional Collaboration & Dependency Management
- **Collaboration with Backend Lead (Phi):** Reviewed the proposed FastAPI endpoints and LiteLLM prompt templates (`SCRUM-48`). Ensured that the token volume of our curated Case 1 dataset fits within LLM context boundaries, and aligned output schemas with MITRE ATT&CK validation logic.
- **Collaboration with Statistics Lead (Nhat):** Coordinated on `SCRUM-45` and `SCRUM-49`. Verified that the 10-table SQLite telemetry schema correctly captures interaction latency, filter queries, and explicit analyst decisions (`[Accept]`, `[Modify]`, `[Reject]`) to allow accurate calculation of NIST AI RMF metrics.
- **Collaboration with Frontend Lead (Tin):** Reviewed React wireframes and UI requirements (`SCRUM-47`) to ensure that evidence logs remain uncorrupted and distinct from AI Copilot suggestions, preventing experimental bias during participant trials.

### Communication Responsiveness & Psychological Safety
- Maintained prompt response times on Discord and email (consistently within 4 hours).
- Actively cultivated a supportive team environment where blockers were addressed constructively during standups, encouraging peers to raise architectural concerns early without friction.

---

## 3. Reflection, Learning and Continuous Improvement

### Critical Reflection on Achievements
Sprint 0 successfully transitioned the project from an abstract concept into an executable engineering plan. We defined realistic, bounded security datasets, established strict experimental protocols (Conditions A, B, and C), and achieved an **86/100 GREEN** client rating.

### Key Challenges and Technical Difficulties Encountered
1. **Context Window vs. Realism Trade-Off:**  
   Enterprise logs generated during cyber incidents easily run into tens of thousands of lines. Feeding entire raw dumps into an LLM causes context exhaustion and excessive API costs. Conversely, over-filtering logs removes the background "noise" essential for testing human and AI triage capabilities. I resolved this by designing a bounded 100–500 row dataset architecture that preserves key parent-child execution branches while keeping token counts manageable.
2. **Research Siloing:**  
   As noted in our mentor's feedback (*"Research is still siloed. Each member understands their own part, but the team has not yet combined it into one document or one design"*), our early weeks were spent working deeply in specialized sub-disciplines. While this produced high-quality individual research, it delayed unified integration.

### Lessons Learned
- In high-stakes domains like cybersecurity, fluent AI outputs cannot be trusted without telemetry verification. Establishing authoritative ground-truth keys early is essential for measuring automation bias.
- To counter complacency and automation bias in collaborative triage (Condition C), the system must introduce intentional "cognitive friction" (such as our proposed **"Skeptical Copilot"**, which presents counterfactual hypotheses rather than unchallenged assertions).
- Early technical alignment across API endpoints, data models, and UI components is critical to prevent late-stage refactoring.

### Concrete Action Plan for Sprint 1
1. **Combine Research into Master Plan:** Consolidate individual research into a single, unified technical architecture document accessible to the entire team.
2. **Pairing and Rapid Prototyping:** Pair the Frontend Lead (Tin) and Backend Lead (Phi) to assemble a running React + FastAPI baseline using the curated **Case 1 (Phishing) dataset**.
3. **Measure Context Limits:** Benchmark the exact token consumption of Case 1 against commercial LLM endpoints (OpenAI / Gemini) to validate latency and context window headroom before commencing participant trials.
