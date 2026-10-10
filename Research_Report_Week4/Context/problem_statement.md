# Problem Statement: Evaluating Human-AI Collaboration for Cybersecurity Incident Investigation

## 1\. Context & Operational Background

Modern Security Operations Centers (SOCs) operate under acute operational strain caused by overwhelming alert volumes, complex distributed environments, and severe analyst fatigue. To triage security incidents, analysts must manually parse and correlate heterogeneous, fragmented log feeds—including endpoint telemetry (Windows Sysmon), network flow records (Zeek), and authentication logs. The cognitive overhead of assembling disparate events into an actionable attack narrative leads to prolonged triage times and inconsistent reporting quality.

## 2\. The Core Problem

To mitigate alert fatigue, organizations are rapidly integrating Large Language Models (LLMs) and generative AI assistants into SOC operations. However, deploying generative AI into mission-critical security workflows introduces three core failure modes that remain inadequately understood and quantified:

### 2.1 Hallucinations and Incorrect Root-Cause Reasoning

Generative models frequently fabricate plausible-sounding indicators of compromise (IOCs), such as phantom IP addresses, non-existent process names, or altered command-line flags. More critically, LLMs can misattribute causality—confusing legitimate administrative tasks with malicious activity or misidentifying the true attack vector.

### 2.2 Automation Bias and Human Over-Reliance

When human analysts are paired with AI assistants that present findings with high syntactic fluency and uncalibrated confidence, analysts are prone to *automation bias*. Inexperienced or fatigued analysts may unthinkingly accept model recommendations without verifying them against raw telemetry logs. This introduces the risk that injected or model-generated errors bypass human review and contaminate the incident record.

### 2.3 Lack of Empirical, Controlled Benchmarks

Current evaluations of AI in cybersecurity focus primarily on log summarization benchmarks or isolated CTF challenges rather than collaborative human-in-the-loop operational dynamics. There is a lack of rigorous, empirical comparative data measuring the exact trade-offs across:

* **Human-Only workflows** (slow, but grounded in evidence),  
* **AI-Only autonomous pipelines** (fast, but susceptible to silent hallucinations and missed context), and  
* **Human \+ AI collaborative teaming** (intended to maximize speed and accuracy, but susceptible to over-reliance and verification overhead).

## 3\. Scope of Impact

Without rigorous evaluation under controlled failure conditions, SOCs risk adopting AI tools that create a false sense of security. Analysts may close tickets faster while simultaneously failing to identify sophisticated lateral movement, misinterpreting attack kill chains, or polluting threat intelligence databases with hallucinated artifacts.

## 4\. Proposed Investigation Focus

This research addresses this gap by implementing an instrumented SOC workbench to empirically measure:

* **Speed vs. Accuracy Trade-Offs:** The measurable shift in Time-to-Triage and IOC extraction precision/recall across all three operational conditions.  
* **Verification Behavior & Over-Reliance:** The frequency with which analysts catch, modify, or blindly accept faulty AI outputs when exposed to deliberately injected model traps.  
* **Safety Alignment:** Grounding the findings within established standards, specifically the **NIST AI Risk Management Framework (AI RMF — Measure Function)**.