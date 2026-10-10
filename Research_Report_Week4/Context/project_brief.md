# Project Brief: Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation

---

## 1\. Executive Summary & Context

Modern Security Operations Centers (SOCs) face escalating alert volumes, complex threat surfaces, and persistent analyst fatigue. While Large Language Models (LLMs) and generative AI assistants promise to accelerate log summarization and threat triaging, uncritical deployment introduces substantial operational risks. These include AI hallucinations (e.g., fabricated IP addresses or incorrect causal attribution), omitted critical evidence, and human automation bias (analysts unthinkingly trusting flawed AI recommendations).

This project delivers an empirical evaluation of a **human-in-the-loop** cybersecurity analysis model. By benchmarking a custom-built investigation workbench across three operational conditions—Human-Only, AI-Only, and Human+AI Collaboration—the study determines whether AI assistance measurably enhances investigation efficiency and accuracy without compromising reliability or oversight.

---

## 2\. Problem Statement

Deploying AI in high-stakes security operations cannot be treated merely as a text-generation exercise. Key challenges include:

* **Operational Latency & Noise:** Tier-1 and Tier-2 analysts spend disproportionate time manually correlating telemetry across heterogeneous log feeds (Sysmon, Zeek, authentication logs).  
* **Safety & Hallucination Risks:** Generative AI tools frequently suffer from factual unreliability, inventing indicators of compromise (IOCs) or presenting plausible but invalid attack chains.  
* **Automation Bias & Oversight Degradation:** When analysts receive authoritative-sounding recommendations, verification diligence drops, leading to uncritically accepted false positives or missed breaches.

Current literature lacks structured, controlled empirical studies comparing the trade-offs of autonomous AI versus collaborative human-AI teaming under intentionally stressed failure conditions.

---

## 3\. Project Objectives & Research Questions

### Objectives

1. **Develop an Interactive SOC Workbench:** Build a full-stack prototype equipped with multi-log telemetry inspection, structured reporting forms, and an interactive AI copilot drawer.  
2. **Conduct Controlled Empirical Trials:** Evaluate a cohort of 10–18 analysts across controlled, counterbalanced incident scenarios.  
3. **Quantify Performance vs. Risk:** Measure whether AI increases throughput and threat-detection accuracy while auditing hallucination rates and human over-reliance.  
4. **Align with AI Governance Standards:** Benchmark evaluation protocols against the **NIST AI Risk Management Framework (AI RMF — Measure Function)**.

### Main Research Question

How do human-only, AI-only, and human–AI workflows compare in the speed, accuracy, and reliability of security operations centre (SOC) incident investigation, and how does AI assistance influence analysts’ reliance on correct and incorrect AI recommendations?

### Sub-Questions

* **Work in Progress**

---

## 4\. Proposed Solution & Experimental Design

The project implements a controlled three-condition trial:

| Condition | Workflow Description | Role of Human / AI |
| :---- | :---- | :---- |
| **Condition A: Human-Only** | Analyst manually inspects raw JSON/CSV telemetry and drafts report. | Baseline manual human workflow; no AI tools accessible. |
| **Condition B: AI-Only** | LLM autonomously ingests logs and produces a structured incident report. | Scripted autonomous batch execution; no human intervention. |
| **Condition C: Human \+ AI** | Analyst uses an integrated AI copilot drawer for querying, timelines, and MITRE mapping. | Collaborative human-in-the-loop workflow with explicit action verification. |

&nbsp;

### Instrumentation & Failure Injection

* **Explicit Action Toggles:** Inline `[Accept]`, `[Modify]`, and `[Reject]` controls for AI suggestions to directly track analyst verification behavior.  
* **Failure-Injection Testbed:** Dedicated poisoned cases containing plausible hallucinations (e.g., phantom IPs, invalid root cause) to test if analysts detect or blindly accept AI errors.

---

## 5\. Scope & Boundaries

### In-Scope

* **Scenarios:** 2–3 standardized incident datasets (100–500 rows each):  
  1. *Phishing \+ Obfuscated PowerShell Execution*.  
  2. *Credential Access & Lateral Movement (e.g., Kerberoasting/RDP)*.  
  3. *Poisoned Admin Case (Ambiguous IT activity to induce hallucinations and test over-reliance)*.  
* **User Study:** 10–18 human participants running counterbalanced trials.  
* **Evaluation Suite:** Statistical validation (ANOVA, t-tests, precision/recall/F1 for IOC extraction) and visualization scripts.

### Out-of-Scope

* Full-scale enterprise SIEM/EDR connectors (no live Splunk, Elastic, or CrowdStrike environments).  
* Live malware dynamic execution or raw PCAP deep packet capture.  
* Automated active containment/remediation execution (no live firewall or network isolation API calls).  
* Production identity/SSO systems (simple session-based participant tracking).

---

## 6\. Target Deliverables

1. **Interactive SOC Workbench:** React frontend (Tailwind CSS / Shadcn UI) \+ FastAPI backend logging full user telemetry and response times.  
2. **AI Copilot & Orchestration Service:** LiteLLM-driven engine enforcing structured JSON schemas via Pydantic/Instructor with MITRE ATT\&CK integration.  
3. **Standardized Scenario Datasets & Ground Truth Keys:** Curated JSON/CSV logs with corresponding ground-truth answer keys.  
4. **Evaluation Engine & Research Report:** Automated evaluation scripts calculating detection accuracy, hallucination frequency, over-reliance scores, and comparative statistical plots.

---

## 7\. Key Success Metrics

* **Investigation Duration:** Time-to-Triage and Time-to-Submission across Conditions A, B, and C.  
* **IOC Detection Quality:** Precision, recall, and F1-score against ground truth.  
* **Hallucination Frequency:** Rate of hallucinated IOCs and invalid causal chains produced by the LLM.  
* **Over-Reliance Score:** Percentage of injected AI traps/hallucinations accepted verbatim by human analysts into final submissions.