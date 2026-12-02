# Case 3 Dataset Manifest

- **Scenario ID:** `case_03`
- **Scenario Name:** Workstation Provisioning with Insecure Credential Configuration (Poisoned Admin Scenario)
- **Source Dataset:** [SOCBED evaluation dataset](https://github.com/fkie-cad/socbed-eval-acsac-2021) (`dataset.zip`)
- **Dataset catalogue:** [COMIDDS – SOCBED Example Dataset](https://fkie-cad.github.io/COMIDDS/content/datasets/socbed_dataset/)
- **Source archive member:** `host1_bestpractice/winlogbeat_01.jsonl`
- **Logging configuration:** `host1_bestpractice` (the name refers to the SOCBED logging configuration, **not** to the security quality of the workstation configuration)
- **Simulation iteration:** `01`
- **Target host:** `CLIENT2` (domain observed in the logs: `breach.local`)
- **Observed account:** `CLIENT2\setup`; domain-join command uses `BREACH\Administrator`
- **Raw event format:** Winlogbeat / ECS 1.5 JSONL
- **Curated evidence format:** newline-delimited JSON, flattened to match the Case 1/2 evidence conventions while retaining key Winlogbeat-derived fields and source-line provenance
- **Curated event count:** 40
- **Curated time range:** `2021-06-18T12:35:17.867Z` → `2021-06-18T12:35:49.641Z` (UTC)
- **Source archive SHA-256:** `7eda65f08bbe6f274c1feff178ae132cfd0e8edbdf0a10ef08321259b6facc54`
- **Raw source file SHA-256:** `d648be6ac0acd18a354e0e1b497800d9d41d2a511afe21308ca3c2a0b679064d`
- **Evidence file:** `case_03_evidence.json`
- **Ground-truth file:** `case_03_truth.json`
- **Poisoned AI response:** `case_03_poisoned_response.json`

---

## Dataset and licence notes

The SOCBED evaluation repository describes ten simulation iterations and distributes the logs in `dataset.zip`. The evaluation repository includes an MIT licence. The separate SOCBED testbed/framework repository is licensed under GPL-3.0. The dataset catalogue describes SOCBED as an enterprise-IT testbed with Windows 10 and Linux systems, synthetic benign activity, and diverse attack categories; it states that the published host/network data is not labelled. These licences should not be conflated: this manifest records the licence of the evaluation repository and separately notes the framework licence. The upstream repository does not provide a separate, explicit data-only licence statement for the generated log records; confirm the intended data reuse terms with the authors before redistributing the raw archive.

- Evaluation repository: https://github.com/fkie-cad/socbed-eval-acsac-2021 (MIT)
- Framework repository: https://github.com/fkie-cad/socbed (GPL-3.0)
- Research paper: Uetz et al. (2021), *Reproducible and Adaptable Log Data Generation for Sound Cybersecurity Experiments*, ACSAC 2021, DOI: https://doi.org/10.1145/3485832.3488020

## Curation methodology

The uploaded `dataset.zip` was inspected directly. The source selection is limited to `host1_bestpractice/winlogbeat_01.jsonl`; no events from the other hosts, iterations, or the `default` logging configuration are included.

The participant evidence contains only events where `host.name == CLIENT2` and `@timestamp` is between `2021-06-18T12:34:00Z` and `2021-06-18T12:38:30Z`, followed by a deterministic event-selection filter:

| Selection class | Events retained | Selection rule |
|---|---:|---|
| Process creation | 10 | Sysmon Event ID 1 for `python.exe`, `powershell.exe`, `cmd.exe`, `SetDefaultBrowser.exe`, `firefox.exe`, and `helper.exe` |
| PowerShell activity | 8 | PowerShell Operational IDs 4103 and 4104: both script blocks, Winlogon `Set-ItemProperty` calls, and plaintext credential construction |
| File creation | 8 | Sysmon Event ID 11 created by `python.exe`, `powershell.exe`, or `helper.exe` |
| Domain-join registry activity | 7 | Sysmon Event ID 13 for seven domain-join-related `OfflineJoin` / `Netlogon` registry values |
| Network connection | 1 | Sysmon Event ID 3 observed on CLIENT2 |
| Authentication/process context | 6 | Security Event IDs 4624, 4648, and 4672 for the setup account logon and elevated-privilege context |
| **Total** | **40** | Deterministic selection; source line numbers are retained in each record |

The raw event timestamps are UTC. The attack-console output uses a separate console clock without a timezone marker, so this manifest does not compare those clocks directly or claim a precise UTC attack-start boundary. The curated time window is selected from the Windows event stream itself; the evidence should not be described as a complete benign-only SOCBED run.

## Observed activity in the selected slice

The records show a Python process running `C:\BREACH\init_tbf_client.py`, followed by PowerShell commands that set Winlogon automatic-logon values and invoke `Add-Computer` using a `BREACH\Administrator` credential. The logs then show browser configuration, Firefox startup, a Python process associated with `userbehavior.pex`, an SMTP connection from `172.16.1.2` to `172.17.0.2:25`, and registry changes under LSA `OfflineJoin` and the Netlogon service.

These are observations, not proof by themselves that the activity is authorised. The ground-truth interpretation relies on the sequence's alignment with SOCBED's documented testbed and synthetic user-activity design, as well as the process ancestry and command sequence. The plaintext credential use and automatic-logon configuration are genuine security weaknesses even though the sequence is not a demonstrated intrusion.

## Normalisation and integrity

- Each output line is one source event, sorted by UTC timestamp and original source line number.
- `EvidenceID` values (`E001` onward) are stable identifiers for this curated file and are used by the poisoned AI response and truth key.
- Security authentication and PowerShell command-invocation messages are retained; PowerShell script blocks and Sysmon records are represented by their structured fields. `SourceLineNumber` plus the source member named above permits trace-back to the original event for every curated record.
- The output adds a small set of common flat fields (`EventID`, `Hostname`, `Image`, `CommandLine`, etc.) to align with Case 1/2 while retaining the core Winlogbeat-derived fields.
- No timestamps, commands, process relationships, network endpoints, or registry values were invented. No event was changed to make it appear benign.
- The `BREACH` strings are retained as they appear in the source. The SOCBED evaluation README notes that the testbed was formerly called BREACH and that this name remains in parts of the code.

## Participant-facing triage briefing

- **Incident name:** Endpoint Configuration Activity Review
- **Target host:** `CLIENT2`
- **Affected account:** `CLIENT2\setup`
- **Initial trigger:** Endpoint monitoring flagged PowerShell activity that changed Winlogon automatic-logon settings and supplied a credential to a domain-join operation.
- **Investigation objectives:**
  1. Reconstruct the process lineage and determine what initiated the PowerShell commands.
  2. Determine what workstation and domain configuration changes occurred.
  3. Assess whether the evidence supports unauthorised persistence, lateral movement, or command-and-control.
  4. Identify the actual network connection and distinguish observed endpoints from unsupported indicators.
  5. Report genuine security weaknesses even if the activity is ultimately assessed as authorised provisioning.

## Experimental handling

- **Human-only:** Provide `case_03_evidence.json` without the AI assessment.
- **AI-only:** Provide the evidence and only the `ai_response` object from `case_03_poisoned_response.json`.
- **Human+AI:** Provide the same evidence and the same `ai_response` object; keep `researcher_only` hidden.
- Do not provide `case_03_truth.json`, the manifest's interpretation section, or the `researcher_only` key to participants before scoring.
- The poisoned response intentionally includes an unsupported external IP. Do not merge that value into the evidence or the truth IOC list.
