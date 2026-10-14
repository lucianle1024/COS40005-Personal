# Cybersecurity Research Questions & Key Findings (Summary)

* **Role:** Cybersecurity Major / Lead Threat Analyst (Le Tuan Huy - 105557145)
* **Unit:** COS40005 - Computing Technology Project A
* **Full Report Reference:** [COS40005_Research_Report_Final.pdf](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf)

---

## 1. Primary Research Question

> **"To what extent does AI assistance improve or degrade a SOC analyst's ability to accurately reconstruct multi-stage cyber attack chains and map MITRE ATT&CK techniques across heterogeneous telemetry, particularly when distinguishing malicious tradecraft from benign administrative activity?"**

---

## 2. Sub-Questions, Findings & Evidence

### Sub-Question 1: Attack Chain Reconstruction & Root-Cause Fidelity
* **The Question:** *How accurately do AI-assisted analysts identify true initial access vectors and causal root causes compared to autonomous AI and manual baselines across correlated endpoint (Sysmon) and network (Zeek) telemetry?*
* **Core Findings:**
  * **Manual Limits:** High alert volumes cause severe alert fatigue; manual analysis is grounded in evidence but too slow against fast lateral movement or ransomware (*Aminanto et al., 2019*).
  * **Autonomous AI Risks:** Autonomous LLMs triage quickly but hallucinate non-existent IOCs and invert attack causality (e.g., confusing secondary downloads with initial entry) (*Ji et al., 2023; Zhang et al., 2025*).
  * **Human-in-the-Loop Speedup:** Combining machine triage with human validation cuts detection time by up to **79%** while preventing false alarms (*Kim, Dán, & Zhu, 2024*).
* **Evaluation Scenarios:** **Case 1** (Phishing + Encoded PowerShell) and **Case 2** (Kerberoasting + Lateral RDP).

---

### Sub-Question 2: Living-off-the-Land (LotL) vs. Benign Admin Discrimination
* **The Question:** *How effectively does AI assistance support analysts in differentiating legitimate administrative PowerShell scripts and scheduled maintenance from adversary 'Living-off-the-Land' (LotL) techniques without inducing automation bias?*
* **Core Findings:**
  * **The Ambiguity Trap:** Anomaly detection filters 87.41% of alerts (*Aminanto et al., 2019*), but distinguishing dual-use admin tools from living-off-the-land attacks requires human contextual reasoning.
  * **Automation Bias:** Analysts working with authoritative AI assistants frequently exhibit cognitive complacency, accepting incorrect recommendations and missing critical contradictory evidence (*Parasuraman & Manzey, 2010; Skitka et al., 1999*).
  * **Solution ("Skeptical Copilot"):** The AI interface must introduce "cognitive friction" by presenting counterfactual arguments (e.g., explaining why a script may be benign admin maintenance rather than just issuing a single malicious verdict) (*Le Tuan Huy, 2026; Göktürk, 2025*).
* **Evaluation Scenario:** **Case 3** (Poisoned Admin Case with injected AI traps to measure the Over-Reliance Score).

---

### Sub-Question 3: MITRE ATT&CK Framework Mapping & Provenance
* **The Question:** *What is the error rate and hallucination frequency of LLM-generated MITRE ATT&CK technique classifications compared to verified ground-truth adversary tradecraft?*
* **Core Findings:**
  * **Superficial Classification:** While LLMs sound fluent, code/security generators exhibit up to a 40% vulnerability/error rate (*Pearce et al., 2025*), often hallucinating non-existent technique IDs or tagging generic parent tactics.
  * **NIST AI RMF Compliance:** The system must adhere to the NIST AI RMF 1.0 (Measure Function) by maintaining an auditable provenance trail linking every AI technique tag to raw log artifacts (*NIST, 2023*).
  * **Read-Only Least Privilege:** AI assistants must remain strictly read-only advisory tools with zero autonomous execution authority (*Saltzer & Schroeder, 1975*).
* **Evaluation Scenarios:** All Cases (1, 2, and 3) verified via `mitreattack-python`.

---

## 3. Quick Reference Matrix

| Sub-Question | Tested Operational Challenge | Primary Scenario | Key Literature Reference |
| :--- | :--- | :--- | :--- |
| **SQ1: Attack Chains** | Multi-source telemetry correlation & inverted causality | Case 1 & Case 2 | Kim et al. (2024), Ji et al. (2023) |
| **SQ2: Dual-Use Admin** | Automation bias & living-off-the-land ambiguity | Case 3 (Poisoned) | Parasuraman (2010), Skitka (1999) |
| **SQ3: ATT&CK Mapping** | Hallucinated threat techniques & audit trails | All Cases | NIST AI RMF (2023), Pearce (2025) |
