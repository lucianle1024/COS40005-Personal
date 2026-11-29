# Case 2 Dataset Selection Rationale

**Case:** Case 2, Credential Access and Lateral Movement
**Author role:** Cybersecurity Lead (Le Tuan Huy)
**Unit:** COS40005 - Computing Technology Project A
**Status:** Working document. Datasets were reviewed from catalogue descriptions, the team manifest and the truth key. No raw dataset file was opened as part of this review.

---

## 1. Selection Criteria

Derived from the Team and Project Plan (Case 2 specification and risk register):

1. **Task fit:** supports correlation of authentication, credential-access and remote-service records.
2. **Single coherent chain:** stages are linked by real shared identifiers (PIDs, sessions, timestamps), not stitched from separate runs.
3. **Format:** JSON, consistent with Case 1.
4. **Size:** fits the token budget without undocumented evidence loss.
5. **Diversity:** differs from Case 1 (Empire PowerShell agent).
6. **Provenance:** licence and source are recordable in the case manifest.

---

## 2. Datasets Reviewed

| # | Dataset | Source | Coverage | Verdict |
|---|---------|--------|----------|---------|
| 1 | `empire_mimikatz_logonpasswords` | OTRF, `credential_access/host` | Mimikatz LSASS credential read on WORKSTATION5 (first `case_02`, 268 events) | **Insufficient alone.** Single host, no lateral movement, close to Case 1. Keep as fallback or matched variant. |
| 2 | `empire_psexec_dcerpc_tcp_svcctl` | OTRF, `lateral_movement/host` (and network) | Empire PsExec remote service creation against WORKSTATION6 | **Fallback.** Lateral movement only; needs pairing with #1. |
| 3 | `LM_sysmon_3_12_13_1_SharpRDP.evtx` | EVTX-ATTACK-SAMPLES | RDP-based lateral movement, Sysmon events | **Rejected.** Raw `.evtx` needs conversion; inconsistent with Case 1 JSON. |
| 4 | Empire Over-Pass-the-Hash | OTRF, `lateral_movement` | `sekurlsa::pth` on WORKSTATION6 | **Rejected.** Single host, local process only, no remote hop. |
| 5 | `cmd_psexec_lsa_secrets_dump` | OTRF, `credential_access` | PsExec running `reg save` to dump LSA secrets | **Rejected.** Runs on the same host; credential-access tagging only. |
| 6 | **`purplesharp_ad_playbook_I`** | OTRF, `lateral_movement` | Password spray (failed), Kerberoasting, share discovery, WinRM to four hosts (`case_02_test2`, 295 events) | **Selected.** Only single recording with authentication, credential-access and remote-service stages. |
| 7 | Splunk attack_data T1021.001 set (`rdp_session_established`, `remote_desktop_connection`, `mstsc_rdp_cmd`, `execution_from_rdp_share`, `terminal_server_reg_created`) | Splunk attack_data | Small RDP fragments (4624 type 10, Zeek conn, `mstsc` command line) | **Only if RDP is mandated.** Fragments from separate runs, mostly XML, no credential stage. |
| 8 | BOTS v3 | Splunk | Large scenario dataset | **Rejected.** Too large; Splunk platform dependencies. |
| 9 | OTRF/Mordor large APT29 sets | OTRF | Multi-stage emulations | **Rejected.** Too large; difficult to build a ground-truth key. |

---

## 3. Selected Dataset: `purplesharp_ad_playbook_I`

**Why it fits**

- One recording as `THESHIRE\pgustavo` from WORKSTATION5.
- Authentication: failed brute-force attempts against 7 domain accounts.
- Credential access: Kerberoasting for 5 SPNs.
- Remote-service records: WinRM processes on WORKSTATION7, WEC, WORKSTATION6 and MORDORDC.
- Different attack family from Case 1 and the same THESHIRE lab.
- Truth is subtle (brute force failed; Kerberoasting and WinRM succeeded), which tests reasoning about what worked versus what failed.

**Known limitations**

- Lateral movement is WinRM, not RDP. Update any documents that describe Case 2 as RDP.
- Credential access is a failed spray plus Kerberoasting, not credential dumping.
- The actor is a scripted adversary-simulation tool (PurpleSharp). The truth key must state how authorisation is treated.
- Activity is compressed into roughly 9 seconds of tool runtime.

---

## 4. Open Actions Before Case 2 Is Frozen

| Priority | Action | Notes |
|----------|--------|-------|
| 1 | Rewrite the participant briefing as a neutral alert | Remove ATT&CK technique IDs, event IDs, the RC4 clue and target hosts. Store the briefing separately from the manifest and truth. |
| 2 | Resolve WEC in the truth key | OTRF describes four target hosts; the key lists three. Check Sysmon 3 destination IPs in the evidence, then add WEC or document it as out of scope. |
| 3 | Rebuild `truth_iocs` | 8 to 12 canonical items. Treat sha256, md5 and sha1 as aliases of one binary. Exclude the victim IP and generic binaries (`cmd.exe`, `powershell.exe`, `wsmprovhost.exe`) from atomic IOCs. |
| 4 | Add evidence-level truth | Ordered attack chain, critical events per stage, and a stated stance on tool authorisation. |
| 5 | Verify and record the licence | The manifest currently says "Apache 2.0 / Open Source". Read the OTRF LICENSE file and record what it says, including the MIT versus GPL-3.0 discrepancy. |
| 6 | Trim for tokens | 655,889 bytes for 295 events is large. Strip duplicated fields and count with a real tokenizer. |
| 7 | Document curation rule | The "keep all attack events" rule is answer-based selection. Record it as case construction in the protocol. |
| 8 | Align remediation text | Seven accounts were sprayed; the remediation lists four. |

**Quick verification commands**

```
jq -r 'select(.EventID==3) | .DestinationIp' case_02_test2_evidence.json | sort | uniq -c
jq -r '.Hostname' case_02_test2_evidence.json | sort | uniq -c
jq -r '.EventID' case_02_test2_evidence.json | sort -n | uniq -c
```

---

## 5. Fallback Plans

1. **Two-stage chain (#1 + #2).** Use only as a constructed case: document every edit, keep original events alongside edited ones, and have an independent reviewer solve it before scoring.
2. **RDP required.** Generate a lab case (credential-access step, then `mstsc` to a second host; collect Sysmon and Security logs and export to JSON). Use Splunk T1021.001 fragments as a reference for expected events, not as the case itself.

**Expected events for an RDP case:** 4624 logon type 10 and 4648 on the target; TerminalServices 1149 and 21/22/25; 4778/4779 session events; Sysmon 3 to port 3389; Sysmon 1 or 4688 for `mstsc.exe`.

**Switch away from `purplesharp_ad_playbook_I` only if:**

1. The evidence lacks usable authentication and remote-execution events across several hosts.
2. It cannot be brought under the token budget after field stripping.
3. The supervisor or client specifically requires RDP.

---

## 6. Sources Referenced

- OTRF Security-Datasets: https://github.com/OTRF/Security-Datasets
- Security Datasets notebooks: https://securitydatasets.com
- EVTX-ATTACK-SAMPLES: https://github.com/sbousseaden/EVTX-ATTACK-SAMPLES
- Splunk attack_data: https://research.splunk.com/attack_data/
- Team and Project Plan (HN_Group5), Case 2 specification and risk register
