# Role Specification: Cybersecurity Major / Lead Threat Analyst

**Project:** Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation  
**Domain Focus:** Threat Intelligence, Incident Scenarios, Ground-Truth Engineering & Security Realism  
**Primary Output:** Standardized Telemetry Datasets, Ground-Truth Evaluation Keys, MITRE ATT&CK Mapping, and SOC Investigation Workflows.

---

## 1. Role Purpose & Core Objective
The Cybersecurity Major owns the domain authority and security realism of the entire study. This role ensures that all experimental data, attack chains, telemetry feeds, and threat models reflect actual Security Operations Center (SOC) triage dynamics. 

The primary mandate is to build the realistic benchmark against which the **Human-Only (Condition A)**, **AI-Only (Condition B)**, and **Human + AI (Condition C)** workflows are evaluated.

---

## 2. Key Responsibilities & Workstreams

### 2.1 Threat Scenario & Telemetry Engineering
Design and curate 3 standardized, bounded incident datasets (100–500 log rows each):

1. **Scenario 1: Phishing & Obfuscated Script Execution**
   * Curate email artifact metadata, process execution logs (Sysmon Event ID 1), obfuscated PowerShell or command-line activity, and outbound command-and-control (C2) beaconing.
2. **Scenario 2: Credential Access & Lateral Movement**
   * Curate authentication events (Windows Event ID 4624/4625), Kerberoasting/ticket requests (Event ID 4769), LSASS access/dumping attempts (Sysmon Event ID 10), and subsequent Remote Desktop Protocol (RDP) or PsExec lateral hops.
3. **Scenario 3: Poisoned / Failure-Injection Case (Ambiguous SysAdmin Activity)**
   * Curate legitimate or dual-use administrative activity (e.g., scheduled batch scripts, IT maintenance remote access, system administration utilities) mixed with noise. 
   * Coordinate with the AI Major (#2) to design deliberate failure modes, ambiguous evidence trails, and plausible hallucinations (e.g., fabricated IP addresses, inverted root-cause causality).

### 2.2 Standardizing Telemetry Formats
* Convert and package heterogeneous log feeds into structured CSV/JSON formats accepted by the workbench:
  * **Endpoint Telemetry:** Windows Security Events and Sysmon (Event ID 1 Process Creation, Event ID 3 Network Connection, Event ID 11 File Creation, Event ID 10 Process Access).
  * **Network Telemetry:** Zeek connection logs (`conn.log`), DNS queries (`dns.log`), and HTTP traffic (`http.log`).
  * **Authentication Telemetry:** Active Directory and host-level logon/logoff trails.
* Ensure log timestamps, hostnames, usernames, and IP addresses align cohesively across all logs in a single case.

### 2.3 Ground-Truth Answer Keys Formulation
For every scenario, construct the formal evaluation standard (e.g., in `data/ground_truth/case_XX_truth.json`):
* **Root-Cause Summary:** The definitive, factual explanation of how the incident started and progressed.
* **Verified Indicators of Compromise (IOCs):**
  * Exact malicious IP addresses.
  * Exact malicious domain names.
  * Suspicious process names, file paths, and hashes.
  * Exploited/compromised user accounts and target hosts.
* **Explicit Benign/Noise List:** Document benign admin tools or noise included in the scenario that must *not* be flagged as malicious (to assess false-positive rates).
* **Ground-Truth Remediation Actions:** Standard incident response playbooks for containment, eradication, and recovery.

### 2.4 MITRE ATT&CK Mapping & Threat Modeling
* Map every malicious behavior in the scenarios to official MITRE ATT&CK tactics, techniques, and sub-techniques (e.g., `T1059.001 - PowerShell`, `T1558.003 - Kerberoasting`, `T1021.001 - Remote Desktop Protocol`).
* Utilize the `mitreattack-python` library or the official STIX/TAXII matrix to ensure technique IDs and descriptions match the MITRE knowledge base.
* Provide reference guidance for the frontend/copilot team on how technique mappings should be validated.

### 2.5 Experiment Support & Analyst Prompt Grounding
* Write the scenario briefing documents provided to trial participants (e.g., initial alert summaries, scope of host networks, domain architecture).
* Review AI system prompt templates (collaborating with AI Major #1) to ensure the AI speaks and reasons like a credible SOC Tier-2/Tier-3 senior analyst.
* Participate in trial observation to verify participants are following realistic investigation steps.

---

## 3. Detailed Phase-by-Phase Task Breakdown

| Phase & Timeline | Specific Cybersecurity Tasks | Target Deliverable |
| :--- | :--- | :--- |
| **Phase 1: Discovery (W1–W2)** | • Define scenario scopes, threat profiles, and investigation criteria.<br>• Review university assessment criteria and align research goals. | Threat Scope Definition in Project Charter. |
| **Phase 2: Research & Baseline (W3–W4)** | • Research open-source datasets (Splunk BOTS, Mordor project, EVTX samples).<br>• Map candidate logs against the MITRE ATT&CK matrix.<br>• Document common analyst workflows in SOC triage. | Literature Review & Threat Intelligence Methodology Report. |
| **Phase 3: Dataset Architecture (W5–W6)** | • Define schema standards for log ingestion (`sysmon.json`, `zeek.csv`).<br>• Formulate the data schema for the ground-truth JSON files with Data Science Major.<br>• Outline the ambiguous admin behavior for Case 3. | Schema Definition & Draft Incident Datasets. |
| **Phase 4: Sprint 1 — Core Scenario (W7–W9)** | • Finalize Case 1 (Phishing + PowerShell) synthetic/sanitized logs.<br>• Author and verify `case_01_truth.json` ground truth.<br>• Validate Case 1 data loading in the SOC workbench UI. | Complete Case 1 dataset & Ground-Truth Key. |
| **Phase 5: Sprint 2 — Integration & Trials (W10–W12)** | • Finalize Case 2 (Lateral Movement) and Case 3 (Poisoned Case) logs and ground truth.<br>• Coordinate with AI Major #2 on injected traps and deceptive IOCs.<br>• Assist in proctoring participant trials (Conditions A & C). | Complete Datasets for Cases 2 & 3, Trial Run Support. |
| **Phase 6: Final Reporting (W13)** | • Analyze threat detection qualitative findings (where humans vs. AI failed).<br>• Contribute to the final project report discussion on SOC operational impact.<br>• Record live incident walkthrough for the video demonstration. | Threat Analysis Section of Report & Video Demo Walkthrough. |

---

## 4. Required Technical Artifacts

The Cybersecurity Major is directly responsible for generating and maintaining these project files:

```text
data/
├── scenarios/
│   ├── case_01_phishing/
│   │   ├── sysmon_events.json       # Sanitized process and network telemetry
│   │   └── zeek_network.csv         # Correlated Zeek connection/DNS logs
│   ├── case_02_lateral_movement/
│   │   ├── security_events.csv      # Windows Event IDs 4624, 4625, 4769
│   │   └── auth_logs.json           # Active Directory authentication traces
│   └── case_03_poisoned_admin/
│       └── sysmon_mixed.json        # Ambiguous IT admin activity with deliberate noise
└── ground_truth/
    ├── case_01_truth.json           # Verified IOCs, MITRE techniques, root cause
    ├── case_02_truth.json           # Verified IOCs, MITRE techniques, root cause
    └── case_03_truth.json           # Truth key + catalog of injected AI traps
```

### Example Ground-Truth JSON Schema (`case_XX_truth.json`)
```json
{
  "scenario_id": "case_01_phishing",
  "title": "Phishing leading to Obfuscated PowerShell Execution",
  "root_cause": "User executed a malicious macro from an invoice attachment, launching encoded PowerShell.",
  "mitre_techniques": [
    { "id": "T1566.001", "name": "Spearphishing Attachment" },
    { "id": "T1059.001", "name": "PowerShell" },
    { "id": "T1071.001", "name": "Web Protocols (C2)" }
  ],
  "ground_truth_iocs": {
    "malicious_ips": ["198.51.100.45"],
    "malicious_domains": ["update-microsoft-cloud[.]net"],
    "compromised_hosts": ["WKSTN-042"],
    "compromised_users": ["jdoe"],
    "malicious_processes": ["powershell.exe -enc SQBFAFgA..."]
  },
  "benign_artifacts_for_noise": [
    "10.0.0.1",
    "ccmexec.exe",
    "backup_service"
  ]
}
```

---

## 5. Collaboration Touchpoints with Other Team Members

* **With Software Developer (Full-Stack):**
  * Provide sample JSON/CSV log lines early so the frontend log table and filter columns can be implemented accurately.
  * Advise on essential SOC UI elements (timestamp sorting, severity badges, raw log viewers).
* **With AI Major #1 (Copilot Lead):**
  * Provide standard SOC terminology, investigative questions, and prompt context to ensure realistic AI answers.
  * Supply MITRE ATT&CK reference data for copilot classification.
* **With AI Major #2 (Adversarial AI Lead):**
  * Brainstorm realistic failure modes and plausible-sounding fake IOCs (e.g., typo-squatted internal IPs, plausible command flags) for the poisoned testbed.
* **With Data Science Major (Evaluation Lead):**
  * Ensure ground-truth dictionaries use exact key-value formats compatible with `scikit-learn` scripts for calculating precision, recall, and F1-scores.