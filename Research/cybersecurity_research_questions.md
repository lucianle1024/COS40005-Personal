# Cybersecurity Domain Research Questions & Literature Findings

## 1. Domain Overview & Role Context

* **Role:** Cybersecurity Major / Lead Threat Analyst
* **Author:** Le Tuan Huy (Student ID: 105557145 / SWH02328)
* **Unit:** COS40005 - Computing Technology Project A
* **Domain Focus:** Threat Intelligence, Attack Chain Reconstruction, Security Realism, and MITRE ATT&CK Mapping
* **Primary Reference:** [COS40005_Research_Report_Final.pdf](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf)

In Security Operations Centers (SOCs), the primary challenge is not whether an AI assistant can summarize isolated log snippets, but whether AI assistance measurably enhances an analyst's ability to accurately detect, investigate, and triage real-world attack chains without degrading operational reliability or inducing uncritical automation bias.

---

## 2. Primary Research Question

> **"To what extent does AI assistance improve or degrade a SOC analyst's ability to accurately reconstruct multi-stage cyber attack chains and map MITRE ATT&CK techniques across heterogeneous telemetry, particularly when distinguishing malicious tradecraft from benign administrative activity?"**

---

## 3. Targeted Sub-Questions & Literature Findings

### 3.1 Sub-Question 1: Attack Chain Reconstruction & Root-Cause Attribution Fidelity

> **"How accurately do AI-assisted analysts identify true initial access vectors and causal root causes compared to autonomous AI and manual human baselines when analyzing correlated endpoint (Sysmon) and network (Zeek) telemetry?"**

#### Investigation Scope:
* Evaluates end-to-end investigation fidelity across **Condition A (Human-Only)**, **Condition B (AI-Only)**, and **Condition C (Human+AI)**.
* Examines whether LLMs synthesize multi-source telemetry coherently or generate inverted causality (e.g., misattributing secondary payloads to primary ingress points).

#### Research & Literature Findings:
1. **The Asymmetric Velocity Crisis in Manual Triage:**
   * Traditional rule-based SIEM systems generate massive alert volumes that induce severe alert fatigue, leading operators to leave critical alerts unexplored (Aminanto et al., 2019).
   * Manual human investigation, while contextually grounded, suffers from significant temporal latency and human error under heavy alert loads (Kim, Dán, & Zhu, 2024). In rapid ransomware deployments or automated lateral movement, manual-only analysis is operationally unsustainable.
2. **Autonomous AI Failure Modes in Root-Cause Reasoning:**
   * Autonomous AI pipelines (Condition B) process high volumes rapidly but lack deterministic grounding (Zhang et al., 2025; Ji et al., 2023).
   * LLMs suffer from generative hallucinations, fabricating indicators of compromise (IOCs) such as phantom IP addresses or non-existent parent processes (Ji et al., 2023).
   * More critically, generative models can confidently invert the causal sequence of an attack chain, misguiding analysts away from the true initial compromise vector (e.g., confusing macro execution in `WINWORD.EXE` with an outbound web request).
3. **The Human-in-the-Loop Advantage:**
   * Active learning and sequential hypothesis testing in Human-in-the-Loop (HITL) frameworks can reduce time-to-detection by up to 79% while preserving low false-alarm rates (Kim, Dán, & Zhu, 2024).
   * The human analyst provides indispensable contextual judgment, validating machine-generated hypotheses against ground-truth logs.

---

### 3.2 Sub-Question 2: Living-off-the-Land (LotL) vs. Benign Admin Discrimination

> **"How effectively does AI assistance support analysts in differentiating legitimate administrative PowerShell scripts and scheduled maintenance tasks from adversary 'Living-off-the-Land' (LotL) techniques without inducing automation bias?"**

#### Investigation Scope:
* Evaluates analyst verification behavior under ambiguous telemetry, directly operationalized in **Case 3 (Poisoned Admin Scenario)**.
* Measures whether analysts uncritically accept authoritative AI recommendations that misclassify dual-use tools.

#### Research & Literature Findings:
1. **The Dual-Use Conundrum in Modern SOCs:**
   * Modern threat actors frequently employ Living-off-the-Land Binaries and Scripts (LOLBAS) such as `powershell.exe`, `wmic.exe`, and `psexec.exe` to blend malicious actions into benign background noise.
   * Statistical anomaly detection can filter up to 87.41% of benign alerts using unsupervised isolation forests (Aminanto et al., 2019), but semantic discrimination of ambiguous administrator intent remains difficult for automated heuristics.
2. **Automation Bias and Cognitive Complacency:**
   * When operators are paired with automated decision aids, they are susceptible to automation bias: heuristically accepting automated system recommendations without independent verification (Parasuraman & Manzey, 2010).
   * Empirical human-factors studies demonstrate that automation bias produces both errors of omission (missing what the aid fails to flag) and commission (following incorrect aid guidance even when valid contradictory evidence is visible) in naive and expert users alike (Skitka, Mosier, & Burdick, 1999).
3. **The "Skeptical Copilot" Countermeasure:**
   * Traditional AI systems project an unwarranted perception of infallibility by presenting a single most-probable verdict (Göktürk, 2025).
   * To counter automation bias, the copilot must be engineered with "cognitive friction": when an ambiguous script is analyzed, the copilot must proactively generate counterfactual hypotheses, presenting the strongest empirical case for why the activity could be legitimate administrative maintenance alongside the malicious hypothesis (Le Tuan Huy, Research Report Final, 2026).

---

### 3.3 Sub-Question 3: Threat Intelligence Framework Alignment & MITRE ATT&CK Mapping

> **"What is the error rate and hallucination frequency of LLM-generated MITRE ATT&CK technique classifications compared to verified ground-truth adversary tradecraft?"**

#### Investigation Scope:
* Benchmarks LLM-extracted ATT&CK technique mappings against official taxonomy standards using `mitreattack-python`.
* Determines whether AI copilot suggestions provide actionable, factually grounded MITRE classifications or superficial, hallucinated tags.

#### Research & Literature Findings:
1. **Syntactic Fluency vs. Semantic Correctness:**
   * LLMs demonstrate impressive syntactic fluency across cybersecurity tasks, but their probabilistic nature frequently results in syntactically plausible yet factually incorrect outputs (Zhang et al., 2025).
   * In software and security contexts, AI generation tools have exhibited error rates where approximately 40% of generated programs were insecure or vulnerable (Pearce et al., 2025). Analogously, LLMs frequently tag broad parent techniques (e.g., `T1059` Command and Scripting Interpreter) while missing precise sub-techniques (e.g., `T1059.001` PowerShell), or inventing non-existent technique identifiers.
2. **Audit Trails & NIST AI RMF Alignment:**
   * In compliance with the NIST AI Risk Management Framework (AI RMF 1.0 - Measure Function), AI systems deployed in critical security operations must provide measurable testing, evaluation, verification, and validation (TEVV) (NIST, 2023).
   * Every AI-suggested ATT&CK technique must maintain an auditable provenance trail directly linking the classification to specific, verifiable log artifacts (e.g., linking `T1558.003 Kerberoasting` to a Windows Event ID 4769 ticket encryption type `0x17`).
3. **Access Boundaries & Least Privilege:**
   * Autonomous AI should never possess direct write access or automated remediation authority based on probabilistic ATT&CK mappings (Saltzer & Schroeder, 1975). The copilot must operate as a strictly read-only analytical tool, requiring explicit human sign-off for any response action.

---

## 4. Operational Alignment with Capstone Scenarios & Jira Backlog

The three sub-questions map directly to the standardized datasets and ground-truth answer keys established in [SCRUM-43.md](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Scrum/SCRUM-43.md):

```
+---------------------------------------------------------------------------------------------------+
|                            RESEARCH QUESTIONS TO SCENARIO MAPPING                                 |
+----------------------------------+----------------------------------+-----------------------------+
| Research Sub-Question            | Primary Evaluation Scenario      | Key Deliverables / Tasks    |
+----------------------------------+----------------------------------+-----------------------------+
| SQ1: Attack Chain Reconstruction | Case 1: Phishing + PowerShell    | - case_01_truth.json        |
|      & Root-Cause Fidelity       | Case 2: Lateral Movement (RDP)   | - SCRUM-53 (Sprint 1)       |
|                                  |                                  | - SCRUM-57 (Sprint 2)       |
+----------------------------------+----------------------------------+-----------------------------+
| SQ2: LotL vs. Benign Admin       | Case 3: Poisoned Admin Case      | - case_03_truth.json        |
|      & Automation Bias           | (Scheduled Task + AI Traps)      | - SCRUM-58 (Sprint 2)       |
|                                  |                                  | - SCRUM-41 (Condition C)    |
+----------------------------------+----------------------------------+-----------------------------+
| SQ3: MITRE ATT&CK Mapping        | All Cases (1, 2, and 3)          | - mitreattack-python matrix |
|      & Provenance Audit          | Verified ATT&CK Keys             | - SCRUM-43 (Sprint 0)       |
|                                  |                                  | - SCRUM-60 (Evaluation)     |
+----------------------------------+----------------------------------+-----------------------------+
```

---

## 5. Peer-Reviewed Academic Citations

* **[1] Aminanto et al. (2019):** M. E. Aminanto, L. Zhu, T. Ban, R. Isawa, T. Takahashi, and D. Inoue, "Combating threat-alert fatigue with online anomaly detection using isolation forest," in *ICONIP 2019, Part I*, Springer, pp. 756-765.
* **[2] Zhang et al. (2025):** J. Zhang et al., "When LLMs meet cybersecurity: A systematic literature review," *Cybersecurity*, vol. 8, no. 1, Art. 55.
* **[3] Parasuraman & Manzey (2010):** R. Parasuraman and D. H. Manzey, "Complacency and bias in human use of automation: An attentional integration," *Human Factors*, vol. 52, no. 3, pp. 381-410.
* **[4] NIST (2023):** National Institute of Standards and Technology, "Artificial Intelligence Risk Management Framework (AI RMF 1.0)," NIST AI 100-1.
* **[5] Ji et al. (2023):** Z. Ji et al., "Survey of hallucination in natural language generation," *ACM Computing Surveys*, vol. 55, no. 12, Art. 248.
* **[6] Pearce et al. (2025):** H. Pearce, B. Ahmad, B. Tan, B. Dolan-Gavitt, and R. Karri, "Asleep at the keyboard? Assessing the security of GitHub Copilot's code contributions," *Communications of the ACM*, vol. 68, no. 2, pp. 96-105.
* **[7] Kim, Dán, & Zhu (2024):** Y. Kim, G. Dán, and Q. Zhu, "Human-in-the-loop cyber intrusion detection using active learning," *IEEE Transactions on Information Forensics and Security*, vol. 19, pp. 8658-8672.
* **[8] Skitka, Mosier, & Burdick (1999):** L. J. Skitka, K. L. Mosier, and M. Burdick, "Does automation bias decision-making?" *International Journal of Human-Computer Studies*, vol. 51, no. 5, pp. 991-1006.
* **[9] Saltzer & Schroeder (1975):** J. H. Saltzer and M. D. Schroeder, "The protection of information in computer systems," *Proceedings of the IEEE*, vol. 63, no. 9, pp. 1278-1308.
* **[10] Göktürk (2025):** M. Göktürk, "An interface evaluation model for usability and perceived security," *IEEE Access*, vol. 13, pp. 91989-92007.
