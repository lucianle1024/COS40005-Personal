# Project Proposal: Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation

---

## 1. Project Title & Overview
* **Title:** Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation[cite: 1, 2]
* **Target Outcome:** A functional human-in-the-loop SOC investigation workbench prototype and an empirical comparative study evaluating Human-Only, AI-Only, and Human+AI collaborative operational workflows[cite: 1, 2].
* **Core Research Question:** Can AI assistance decrease cybersecurity investigation duration or improve threat detection accuracy without introducing unacceptable risks of hallucinations, incorrect reasoning, or human analyst over-reliance[cite: 1, 2]?

---

## 2. Project Motivation & Business Case
Security Operations Centers (SOCs) are overwhelmed by alert fatigue and telemetry volume, prompting widespread adoption of Large Language Models (LLMs)[cite: 1, 2]. While AI can accelerate initial log parsing, deploying unvalidated generative systems carries substantial operational liability[cite: 1, 2]. Hallucinated indicators of compromise (IOCs) pollute threat feeds, while automation bias encourages analysts to unthinkingly trust faulty causal chains[cite: 1, 2]. 

This project provides an empirical, risk-focused evaluation framework[cite: 1]. Rather than viewing AI strictly as an efficiency tool, it quantifies the safety, reliability, and oversight trade-offs of human-AI teaming aligned with the **NIST AI Risk Management Framework (AI RMF — Measure Function)**[cite: 1, 2].

---

## 3. Scope & Phased Implementation Plan

### Phase 1: Prototype Development & Architecture
* **Frontend Workbench (React / Tailwind CSS / Shadcn UI):** Build a multi-panel SOC interface featuring a tabular telemetry viewer (Sysmon, Zeek, authentication logs), an interactive AI Copilot drawer, and a structured Incident Report form[cite: 1].
* **Backend API & Orchestration (FastAPI + LiteLLM):** Serve scenario datasets, execute structured LLM queries via Pydantic/Instructor, map MITRE ATT&CK techniques, and record telemetry timestamps[cite: 1].
* **Instrumentation Engine:** Implement timer modules, interaction trackers (prompts sent, dwell times), and explicit inline `[Accept]`, `[Modify]`, and `[Reject]` controls for AI suggestions[cite: 1].

### Phase 2: Scenario Design & Trap Formulation
Curate three standardized incident datasets (100–500 rows each in JSON/CSV) with ground-truth keys[cite: 1]:
1. **Case 1 (Phishing & Execution):** Phishing email leading to obfuscated PowerShell execution[cite: 1].
2. **Case 2 (Lateral Movement):** Credential dumping, Kerberoasting, and RDP movement[cite: 1].
3. **Case 3 (Poisoned / Failure-Injection Case):** Ambiguous system administration activity combined with deliberate model failure modes (hallucinated IPs, inverted causality) to test analyst over-reliance[cite: 1].

### Phase 3: Empirical Experimentation
* **Cohort:** Recruit 10–18 participants evaluated under counterbalanced, within-subjects conditions[cite: 1].
* **Conditions:**
  * *Condition A (Human Only):* Analysts investigate raw logs and complete reports without AI assistance[cite: 1].
  * *Condition B (AI Only):* Autonomous batch pipeline generates triage reports directly from logs[cite: 1].
  * *Condition C (Human + AI):* Analysts investigate collaboratively using the AI Copilot workbench[cite: 1].

### Phase 4: Statistical Analysis & Reporting
* Use `scikit-learn` to calculate precision, recall, and F1-scores for extracted IOCs against ground-truth keys[cite: 1].
* Use `scipy` and `statsmodels` to run t-tests and ANOVA across conditions for triage duration, hallucination frequencies, and over-reliance rates[cite: 1].
* Produce comparative plots (`seaborn`/`matplotlib`) and a comprehensive final research report[cite: 1].

---

## 4. Work Breakdown & Proposed Timeline

| Sprint / Week | Focus Area | Key Deliverables |
| :--- | :--- | :--- |
| **Weeks 1–2** | System Design & Backend Setup | FastAPI routes, SQLite database schemas, LiteLLM/Pydantic structured output pipeline[cite: 1]. |
| **Weeks 3–4** | Frontend Development | React investigation workbench, telemetry viewer, report form, and Copilot drawer[cite: 1]. |
| **Weeks 5–6** | Dataset & Scenario Engineering | Synthetic Sysmon/Zeek/Auth datasets for Cases 1–3 and verified ground-truth answer keys[cite: 1]. |
| **Weeks 7–8** | User Study Execution | Batch AI-only runs (Condition B) and participant experiment trials (Conditions A & C)[cite: 1]. |
| **Weeks 9–10** | Data Analysis & Final Documentation | Statistical evaluations, performance plots, NIST AI RMF synthesis, and project report[cite: 1, 2]. |

---

## 5. Risk Assessment & Mitigation Strategies

| Risk | Impact | Likelihood | Mitigation Strategy |
| :--- | :--- | :--- | :--- |
| **LLM Output Non-Determinism** | High | Medium | Enforce low sampling temperatures and strict JSON schema validation via Pydantic/Instructor[cite: 1]. |
| **Participant Learning Effect** | Medium | High | Apply counterbalanced Latin Square scenario rotation across conditions[cite: 1]. |
| **API Cost or Rate Limits** | Medium | Low | Support fallback to local quantized models via Ollama (e.g., Llama 3) through the unified LiteLLM client[cite: 1]. |
| **Scope Creep (Live SIEM / Malware)** | High | Medium | Strictly bound scope to pre-packaged static JSON/CSV datasets; exclude live integrations or malware execution[cite: 1]. |

---

## 6. Required Resources & Tech Stack
* **Languages & Frameworks:** Python (FastAPI, Pandas, Scipy, Statsmodels), JavaScript/TypeScript (React, Vite, Tailwind CSS)[cite: 1].
* **AI Orchestration & Threat Intel:** LiteLLM (OpenAI/Anthropic/Gemini APIs), Ollama (optional local inference), `mitreattack-python`[cite: 1].
* **Storage & Telemetry:** SQLite database and JSONL trial logs[cite: 1].
* **Human Cohort:** 10–18 analysts or relevant computing/security students[cite: 1].

---

## 7. Success Criteria & Expected Impact
1. **Fully Functional Testbed:** Delivery of the complete SOC workbench repository with reproducible scenario loaders[cite: 1].
2. **Actionable Empirical Evidence:** Quantifiable metrics answering whether human-AI collaboration improves speed and accuracy compared to human-only baselines[cite: 1].
3. **Safety & Oversight Benchmarks:** Quantified over-reliance and hallucination rates establishing baseline behavioral metrics for AI safety in cyber operations[cite: 1].