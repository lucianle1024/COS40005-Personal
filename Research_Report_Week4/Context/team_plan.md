# Team Work Breakdown & Phased Execution Plan (5 Members)

## 1\. Team Roles & Workstreams

With 5 members and distinct skill sets, we can parallelize the work perfectly. Each member owns a specific domain of the project.

### Role 1: Software Development Major (Full-Stack Engineer)

* **Focus:** App Architecture, React Frontend, and FastAPI Plumbing.  
* **Research Focus:**  
  * How to implement fine-grained user telemetry in React (tracking clicks, time spent on components).  
  * FastAPI asynchronous endpoints and integrating SQLite/SQLAlchemy for rapid prototyping.  
  * Modern UI frameworks (Tailwind, Shadcn UI) to quickly build the "SOC Workbench" interface.  
* **Task / Responsibilities:**  
  * Scaffold the React/Vite project and the FastAPI backend structure.  
  * Build the UI components: Evidence Telemetry Viewer, Copilot Drawer, and Report Form.  
  * Implement API routing and the SQLite database schema to store logs and telemetry.  
* **Independence:** Can start immediately using mock JSON data for logs and API responses to build the UI and test API endpoints.

### Role 2: AI Major \#1 (AI Copilot & Prompt Engineering)

* **Focus:** LLM Orchestration and The Collaborative AI.  
* **Research Focus:**  
  * Prompt engineering techniques for log analysis (e.g., Chain-of-Thought reasoning for cybersecurity).  
  * Tools to enforce strict JSON structured outputs from LLMs (e.g., `pydantic`, `instructor`, OpenAI Structured Outputs).  
  * Context window management (how to fit large CSV/JSON log files into a model's prompt efficiently).  
* **Task / Responsibilities:**  
  * Integrate LLM APIs (e.g., LiteLLM, OpenAI, Ollama) into the backend.  
  * Develop and refine prompt templates for log summarization and threat-hunting Q\&A.  
  * Ensure strict JSON structured outputs.  
* **Independence:** Can start immediately by prototyping prompts in Jupyter Notebooks or testing APIs using sample log text.

### Role 3: AI Major \#2 (Autonomous AI & Failure Injection)

* **Focus:** Condition B (AI-Only) and AI Traps.  
* **Research Focus:**  
  * "Automation Bias" and human-computer interaction (HCI) research to understand how users over-rely on AI.  
  * Adversarial AI and how to deliberately induce model hallucinations or false confidence in security contexts.  
  * Automated testing frameworks for LLMs.  
* **Task / Responsibilities:**  
  * Build the autonomous script to execute the AI-Only baseline across all cases.  
  * Design the deliberate "AI traps" (hallucinated IPs, false causality) for the poisoned scenario to test human over-reliance.  
  * Benchmark baseline model performance (hallucination frequency).  
* **Independence:** Can work in parallel with AI Major \#1, focusing on adversarial prompt engineering and the automation pipeline.

### Role 4: Cybersecurity Major (Threat Intel & Scenario Design)

* **Focus:** Log Datasets, Ground Truth, and Security Realism.  
* **Research Focus:**  
  * The **MITRE ATT\&CK Framework** and mapping specific logs to attack techniques.  
  * Understanding common log formats (Windows Sysmon, Zeek network logs).  
  * Sigma rules and how modern SOCs structure their threat alerts (mentioned in your meeting notes).  
  * Researching open-source incident datasets (e.g., Splunk BOTS, Mordor).  
* **Task / Responsibilities:**  
  * Source or synthesize realistic log datasets (Phishing, Lateral Movement).  
  * Map attack behaviors to the MITRE ATT\&CK framework.  
  * Create the absolute "Ground Truth" keys for each case (the correct root cause and exact IOCs) against which the AI and humans will be scored.  
* **Independence:** Can work entirely independently in the initial phases, generating JSON/CSV log files and threat models.

### Role 5: Data Science Major (Metrics, Telemetry & Evaluation)

* **Focus:** Experiment Logistics and Statistical Analysis.  
* **Research Focus:**  
  * The **NIST AI Risk Management Framework (AI RMF)**, specifically the "Measure" function.  
  * Statistical significance testing for user studies (ANOVA, paired t-tests, within-subjects counterbalancing).  
  * Precision, Recall, and F1-score calculations for evaluating AI data extraction (IOCs).  
* **Task / Responsibilities:**  
  * Define the telemetry data structure (how clicks, timers, and edits are logged).  
  * Write evaluation scripts (`scikit-learn`, `pandas`) to calculate F1-scores, precision, recall, and over-reliance metrics.  
  * Conduct the final statistical analysis (t-tests/ANOVA) on the experimental results and generate data visualizations.  
* **Independence:** Can start immediately by writing evaluation scripts using synthetic/dummy output data to ensure the math and statistical tests are ready.

---

## 2\. Capstone Project Lifecycle Plan

To ensure everything integrates smoothly across 5 members and aligns with the university grading rubric, follow these phases:

### Phase 1: Discovery & Project Definition (Week 1-2)

* **Overall Goal:** Understand the context and formalize the team structure.  
* **Key Tasks:**  
  * **Team Leader:** Set up GitHub, Jira, and Google Drive architecture.  
  * **Team:** Define the core scope and objectives (Conditions A, B, and C).  
  * **AI \#1:** Identify infrastructure needs (API limits, model sizing).  
* **Deliverable:** Initial Project Charter.

### Phase 2: Research Foundation (Week 3-4)

* **Overall Goal:** Establish the research methodology and literature backing.  
* **Key Tasks:**  
  * **Team Leader (Cybersec):** Identify SOC log datasets and map them to MITRE ATT\&CK.  
  * **AI \#2:** Review literature on LLM hallucinations and automation bias.  
  * **Data Science:** Define the statistical methodology (NIST AI RMF, ANOVA, F1 scores).  
* **Deliverable:** Formal Research Report.

### Phase 3: Requirements, Architecture & Baseline (Week 5-6)

* **Overall Goal:** Technical planning and system design.  
* **Key Tasks:**  
  * **Software Dev:** Define functional UI requirements for the SOC Workbench.  
  * **AI \#1:** Architect LLM prompt routing and JSON schemas.  
  * **Data Science:** Define the SQLite database schema for logging user telemetry (clicks/timers).  
* **Deliverable:** System Architecture Baseline & Risk Assessment.

### Phase 4: Sprint 1 \- Core Prototype (Week 7-9)

* **Overall Goal:** Build the foundation of the app and test the first scenario.  
* **Key Tasks:**  
  * **Software Dev:** Scaffold React/FastAPI and build the Evidence Viewer UI.  
  * **Team Leader:** Format Case 1 (Phishing) logs and write the Ground Truth key.  
  * **AI \#1:** Test and refine Q\&A prompt templates.  
  * **AI \#2:** Build V1 of the autonomous "AI-only" (Condition B) script.  
  * **Data Science:** Write parsing scripts for the raw telemetry database.  
* **Deliverable:** First working increment & Sprint 1 Retrospective (IC-SR).

### Phase 5: Sprint 2 \- Integration & Execution (Week 10-12)

* **Overall Goal:** Complete complex features, inject traps, and run the experiment.  
* **Key Tasks:**  
  * **Team Leader:** Prepare Case 2 and Case 3 logs.  
  * **AI \#2:** Inject deliberate hallucination traps into the Case 3 AI pipeline.  
  * **Team:** Run human participants through the platform for trials.  
  * **Data Science:** Calculate final F1 scores, Recall, and perform statistical analysis.  
* **Deliverable:** Finished Application, Experiment Data & Sprint 2 Retrospective.

### Phase 6: Presentation & Closure (Week 13\)

* **Overall Goal:** Final deliverables and assessment.  
* **Key Tasks:**  
  * **Data Science:** Prepare evaluation slides with data plots.  
  * **Team Leader & Software Dev:** Record a polished Video Demo of the SOC UI and traps.  
  * **Team:** Complete peer reviews and finalize GitHub handover documentation.  
* **Deliverable:** Final Presentation & Handover.