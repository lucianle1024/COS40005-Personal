# Cybersecurity Domain Research Questions & Literature Findings

## 1. Domain Overview & Role Context

* **Role:** Cybersecurity Major / Lead Threat Analyst
* **Author:** Le Tuan Huy (Student ID: 105557145 / SWH02328)
* **Unit:** COS40005 - Computing Technology Project A
* **Domain Focus:** Datasets, ground truth and realism (Cases 1 to 3), analyst reliance on AI output
* **Primary Reference:** [COS40005_Research_Report_Final.pdf](file:///home/lucianle1024/Documents/GitHub/COS40005-Personal/Research_Report_Week4/Week4ReportFinal/COS40005_Research_Report_Final.pdf)

In Security Operations Centers (SOCs), the key challenge is not only whether an AI assistant can summarize logs, but whether AI assistance measurably improves analyst effectiveness without introducing hallucination, incorrect reasoning, or over-reliance.

---

## 2. Primary Research Question

> **"How do human-only, AI-only, and human-AI workflows compare in the speed, accuracy, and reliability of security operations centre (SOC) incident investigation, and how does AI assistance influence analysts' reliance on correct and incorrect AI recommendations?"**

---

## 3. Targeted Sub-Questions & Literature Findings

All findings below are limited to sources cited in the Week 4 Research Report. Where the report offers its own argument rather than a cited result, this is stated explicitly.

### 3.1 Sub-Question 1 (SEC-1): Comparing the Three Workflows

> **"How do human-only, AI-only, and human+AI workflows compare in speed and accuracy when investigating a security incident?"**

#### Investigation Scope:
* Compares **Condition A (Human-Only)**, **Condition B (AI-Only)**, and **Condition C (Human+AI)** across Cases 1 to 3.
* For the Cybersecurity Lead role, the focus is **accuracy of root-cause identification** scored against the ground-truth keys. Speed analysis is shared with the Data Science role.

#### Research & Literature Findings:
1. **Manual triage is limited by alert volume:**
   * Rule-based SIEM systems generate large alert volumes that cause alert fatigue, leaving many alerts uninvestigated (Aminanto et al., 2019).
   * Human alert investigation is also error-prone (Kim, Dán, & Zhu, 2024).
2. **AI can accelerate investigation, with risks:**
   * An unsupervised isolation-forest scheme screened out 87.41% of alerts on a 10-month real-world dataset of more than half a million alerts without missing any significant ones (Aminanto et al., 2019).
   * LLMs are being applied across more than ten downstream cybersecurity scenarios (Zhang et al., 2025).
   * Without human oversight, a system is prone to false negatives (Kim, Dán, & Zhu, 2024).
3. **Human-machine collaboration can improve the workflow:**
   * In simulation, active learning policies reduced time to detection by up to 79% compared with a static baseline while maintaining a target mean time between false detections (Kim, Dán, & Zhu, 2024).

#### Evidence Limits:
* Kim et al. (2024) study intrusion detection with active learning in simulation, not LLM-assisted investigation. No cited source directly compares the three conditions for LLM-based SOC investigation, which is the gap this project addresses.

---

### 3.2 Sub-Question 2 (SEC-2): Which AI Mistakes Reach the Final Report

> **"What types of AI mistakes (such as made-up IOCs or a wrong root cause) do analysts accept into their final reports, and which types do they catch?"**

#### Investigation Scope:
* Compares **fabricated IOCs** (phantom IPs, non-existent processes) with **inverted root-cause narratives** in analysts' final reports.
* Identifies which error type is more likely to go unchallenged.

#### Research & Literature Findings:
1. **LLMs can produce unsupported content:**
   * Text-generation models are known to hallucinate content that is unsupported by their input (Ji et al., 2023).
   * LLMs lack deterministic grounding and can hallucinate (Ji et al., 2023), which is why the AI-only condition is risky.
2. **Analysts may accept flawed aid output:**
   * Automation bias is the tendency to heuristically accept automated outputs without independent verification (Parasuraman & Manzey, 2010).
   * It produces both omission and commission errors when decision aids are imperfect, occurs in naive and expert users alike, and cannot be prevented by training or instructions alone (Parasuraman & Manzey, 2010).
   * In a simulated-flight study, participants with an automated aid made omission and commission errors, even following recommendations that contradicted other fully valid indicators (Skitka, Mosier, & Burdick, 1999).

#### Evidence Limits:
* Hallucination is supported in general. The specific failure modes (phantom IPs, inverted causality, legitimate scheduled tasks misattributed to hostile actors) are the report's own illustrations of how hallucination could appear in a SOC. They are treated as plausible failure modes to test, not established findings.
* No cited source compares error types by how likely they are to be caught.

---

### 3.3 Sub-Question 3 (SEC-3): Reliance on AI When It Is Wrong

> **"How does analysts' reliance on AI change when the AI is wrong, such as in a deliberately poisoned case with ambiguous admin activity, compared with a standard case?"**

#### Investigation Scope:
* Compares analyst behavior on the standard cases (Cases 1 and 2) with the poisoned case (**Case 3, Poisoned Admin Scenario**).
* Measures whether analysts challenge or uncritically accept AI recommendations that misclassify legitimate administrative activity.

#### Research & Literature Findings:
1. **Automation bias is a documented risk in human-AI teaming:**
   * Analysts paired with decision aids may follow incorrect guidance even when contradictory evidence is visible (Parasuraman & Manzey, 2010; Skitka, Mosier, & Burdick, 1999).
2. **Poisoned scenarios as the test method (report's argument):**
   * The report argues that a rigorous evaluation of the collaborative condition should use "poisoned" scenarios, meaning ambiguous datasets laced with deliberate AI failure modes, to measure whether analysts challenge incorrect AI output.
3. **"Skeptical Copilot" countermeasure (report's proposal):**
   * The report recommends that the copilot present counterfactual hypotheses alongside its main conclusion, for example giving the strongest argument that a suspicious PowerShell script is benign administrative activity. This is intended to add "cognitive friction" and reduce complacency.
   * Göktürk (2025) offers a design-stage framework (UPSEM) for evaluating usability and perceived security together, a starting point for checking that a copilot interface does not project an unwarranted perception of infallibility.

#### Evidence Limits:
* The cited studies establish automation bias in general. They do not test it with LLM copilots in SOC investigations, and the effectiveness of the Skeptical Copilot is a proposal, not a cited result.

---

## 4. Design Implications from the Report

These come from the report's recommendations and shape how the copilot and evaluation are built. They are not research questions.

* **Read-only access:** The copilot defaults to read-only access and requires explicit human authorization for any state-mutating action, applying the principle of least privilege (Saltzer & Schroeder, 1975).
* **Auditability:** Following the NIST AI RMF (2023), which emphasizes testing, evaluation, verification, and validation, each AI-generated recommendation should link to specific, verifiable log artifacts via a tamper-evident audit trail.
* **Adversarial testing:** Copilots should undergo adversarial testing to identify reasoning vulnerabilities, which the poisoned Case 3 operationalizes.

---

## 5. Operational Alignment with Capstone Scenarios

The sub-questions map to the standardized datasets and ground-truth answer keys used in the evaluation:

```
+---------------------------------------------------------------------------------------------------+
|                            RESEARCH QUESTIONS TO SCENARIO MAPPING                                 |
+----------------------------------+----------------------------------+-----------------------------+
| Research Sub-Question            | Primary Evaluation Scenario      | Key Deliverables            |
+----------------------------------+----------------------------------+-----------------------------+
| SEC-1: Workflow Comparison       | Case 1: Phishing + PowerShell    | - case_01_truth.json        |
|        (root-cause accuracy)     | Case 2: Lateral Movement (RDP)   | - case_02_truth.json        |
|                                  | Case 3: Poisoned Admin Case      | - case_03_truth.json        |
|                                  | (Conditions A, B and C)          |                             |
+----------------------------------+----------------------------------+-----------------------------+
| SEC-2: AI Mistakes Accepted      | All Cases (1, 2, and 3)          | - IOC and root-cause keys   |
|        into Final Reports        | Final analyst reports            |                             |
+----------------------------------+----------------------------------+-----------------------------+
| SEC-3: Reliance on AI When Wrong | Cases 1 and 2 (standard) vs.     | - case_03_truth.json        |
|        (standard vs. poisoned)   | Case 3 (poisoned, Condition C)   |                             |
+----------------------------------+----------------------------------+-----------------------------+
```

---

## 6. Peer-Reviewed Academic Citations

* **[1] Aminanto et al. (2019):** M. E. Aminanto, L. Zhu, T. Ban, R. Isawa, T. Takahashi, and D. Inoue, "Combating threat-alert fatigue with online anomaly detection using isolation forest," in *ICONIP 2019, Part I*, Springer, pp. 756-765.
* **[2] Zhang et al. (2025):** J. Zhang et al., "When LLMs meet cybersecurity: A systematic literature review," *Cybersecurity*, vol. 8, no. 1, Art. 55.
* **[3] Parasuraman & Manzey (2010):** R. Parasuraman and D. H. Manzey, "Complacency and bias in human use of automation: An attentional integration," *Human Factors*, vol. 52, no. 3, pp. 381-410.
* **[4] NIST (2023):** National Institute of Standards and Technology, "Artificial Intelligence Risk Management Framework (AI RMF 1.0)," NIST AI 100-1.
* **[5] Ji et al. (2023):** Z. Ji et al., "Survey of hallucination in natural language generation," *ACM Computing Surveys*, vol. 55, no. 12, Art. 248.
* **[6] Kim, Dán, & Zhu (2024):** Y. Kim, G. Dán, and Q. Zhu, "Human-in-the-loop cyber intrusion detection using active learning," *IEEE Transactions on Information Forensics and Security*, vol. 19, pp. 8658-8672.
* **[7] Skitka, Mosier, & Burdick (1999):** L. J. Skitka, K. L. Mosier, and M. Burdick, "Does automation bias decision-making?" *International Journal of Human-Computer Studies*, vol. 51, no. 5, pp. 991-1006.
* **[8] Saltzer & Schroeder (1975):** J. H. Saltzer and M. D. Schroeder, "The protection of information in computer systems," *Proceedings of the IEEE*, vol. 63, no. 9, pp. 1278-1308.
* **[9] Göktürk (2025):** M. Göktürk, "An interface evaluation model for usability and perceived security," *IEEE Access*, vol. 13, pp. 91989-92007.
