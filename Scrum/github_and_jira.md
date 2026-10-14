# COS40005 - Repository Reference & Structure

## Repository Information
- **GitHub Repository URL**: [https://github.com/lucianle1024/COS40005](https://github.com/lucianle1024/COS40005)

---

## Directory & File Structure

```text
COS40005/
├── .github/
│   ├── ISSUE_TEMPLATE/
│   ├── pull_request_template.md
│   └── workflows/
├── .gitignore
├── CONTRIBUTING.md
├── EVIDENCE_POLICY.md
├── FOLDER_GUIDE.md
├── GITHUB_SETUP_CHECKLIST.md
├── GOOGLE_DRIVE_INDEX.md
├── README.md
├── ai-usage/
├── data/
├── docs/
│   ├── project-management/
│   └── technical/
├── evidence/
│   ├── individual/
│   ├── process/
│   ├── product/
│   └── research/
├── handover/
├── research/
│   ├── experiments/
│   ├── literature/
│   ├── methodology/
│   └── results/
├── SCAF-COS40005-Team/
│   └── 02_Individual_Assessment/
│       └── Student_XX/
│           └── 01_Research_Report_W4/
├── src/
└── tests/
```

---

## Directory Overview

| Directory / File | Description |
| :--- | :--- |
| **`.github/`** | GitHub community health files, issue templates, PR templates, and GitHub Actions workflows. |
| **`ai-usage/`** | Logs, prompts, and disclosures documenting generative AI usage across the project. |
| **`data/`** | Datasets, telemetry samples, and experimental input data. |
| **`docs/`** | Documentation broken down into project management and technical specifications. |
| **`evidence/`** | Evidence artifacts categorized by individual contributions, process trails, product deliverables, and research. |
| **`handover/`** | Transition materials, knowledge transfer documents, and final project handover artifacts. |
| **`research/`** | Research workstreams covering literature reviews, methodology, experiments, and results analysis. |
| **`SCAF-COS40005-Team/`** | Assessment folders and individual student deliverables (e.g., Week 4 Research Report). |
| **`src/`** | Source code and implementation scripts. |
| **`tests/`** | Unit, integration, and automated testing suites. |
| **`CONTRIBUTING.md`** | Guidelines for contributing and team workflow rules. |
| **`EVIDENCE_POLICY.md`** | Policies and requirements for documenting and archiving evidence. |
| **`FOLDER_GUIDE.md`** | Guidance on repository organization. |
| **`GITHUB_SETUP_CHECKLIST.md`**| Checklist for initial team setup and repo configuration. |
| **`GOOGLE_DRIVE_INDEX.md`** | Index linking to shared Google Drive folder resources. |
| **`README.md`** | Primary project overview. |

---

## Project Management (Jira Scrum Board)

### Board Information
- **Jira Board URL**: [https://docs.google.com/spreadsheets/d/1LmcV6Eh-0EZ_davpKYino-Fvj2o9oH0gQnpBp5K17tM/edit?usp=sharing](https://docs.google.com/spreadsheets/d/1LmcV6Eh-0EZ_davpKYino-Fvj2o9oH0gQnpBp5K17tM/edit?usp=sharing)

---

### Sprint Schedule & Task Breakdown

#### Sprint 0 (Week 1–6): Research & Architecture Foundation
- **Dates**: 17 Sep – 25 Oct
- **Goal**: *Lock the scope, research and design so building can start*
- **Work Items**: 11 tasks

| Task Summary | Epic / Category |
| :--- | :--- |
| Set up GitHub and Jira board | Documentation |
| Define project scope and Conditions A/B/C | Stakeholder & Requirements |
| Identify infrastructure needs | Stakeholder & Requirements |
| Identify SOC datasets and map MITRE | Research |
| Review literature on AI hallucinations | Research |
| Define statistical methodology | Research |
| Submit formal Research Report | Documentation |
| Define UI functional requirements | Stakeholder & Requirements |
| Architect LLM routing and FastAPI schema | Architecture & Design |
| Define SQLite telemetry schema | Architecture & Design |
| Assess LLM context limit risks | Security & Risk |

---

#### Sprint 1 (Week 7–9): Prototype Implementation
- **Dates**: 29 Oct – 15 Nov
- **Goal**: *Get a working end-to-end prototype on Case 1*
- **Work Items**: 6 tasks

| Task Summary | Epic / Category |
| :--- | :--- |
| Scaffold React and FastAPI repos | Development |
| Build React Evidence Viewer | Development |
| Prepare Case 1 (Phishing) logs | Development |
| Test Q&A prompt templates | Experimentation |
| Develop Condition B automated script | Development |
| Sprint 1 Testing | Testing & Validation |

---

#### Sprint 2 (Week 10–12): Integration, Trap Injection & Experimentation
- **Dates**: 19 Nov – 6 Dec
- **Goal**: *Finish the system, inject the traps and run the experiment*
- **Work Items**: 5 tasks

| Task Summary | Epic / Category |
| :--- | :--- |
| Prepare Case 2 and Case 3 logs | Development |
| Inject hallucination traps in Case 3 | Development |
| Execute human participant trials | Experimentation |
| Calculate final statistics | Experimentation |
| Test full UI integration | Testing & Validation |

---

#### Sprint 3 (Week 13): Evaluation, Demo & Handover
- **Dates**: 10 Dec – 17 Dec
- **Goal**: *Present results and hand over*
- **Work Items**: 3 tasks

| Task Summary | Epic / Category |
| :--- | :--- |
| Record Video Demo | Presentation |
| Prepare evaluation slides | Presentation |
| Finalize project handover | Handover |


