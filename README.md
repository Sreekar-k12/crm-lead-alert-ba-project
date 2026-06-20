# CRM Lead Alert System — Business Requirements Document

A complete Business Analyst deliverable package for an automated 
lead inactivity alert system at NorthCart Retail (Canada).

---

## Project Overview
NorthCart's sales team was losing an estimated **$2.6M annually** due 
to leads going cold without automated follow-up alerts. As the Business 
Analyst on this project, I produced a full set of BA artifacts — from 
problem statement through to UAT plan — ready for handoff to a 
development team.

---

## The Business Problem
- Sales reps manually check CRM pipeline for inactive leads
- No automated alert exists when a lead goes cold
- Managers only discover cold leads in weekly manual reviews
- Estimated 20% of leads go cold — costing $50,000/week

---

## The Solution Designed
An automated CRM alert system that:
- Detects leads with no activity for 7+ days
- Notifies the assigned sales rep automatically
- Escalates to the sales manager at 14 days
- Logs all alert events for audit purposes

---

## BA Deliverables

| Document | Description |
|---|---|
| [Problem Statement](documents/01_problem_statement.md) | Business problem, impact, stakeholders, success criteria |
| [Gap Analysis](documents/02_gap_analysis.md) | Current vs future state comparison with MoSCoW prioritisation |
| [BRD](documents/03_BRD.md) | Full business requirements document with functional and non-functional requirements |
| [User Stories](documents/04_user_stories.md) | 8 user stories with Gherkin acceptance criteria |
| [UAT Plan](documents/05_uat_plan.md) | 7 test cases, defect classification, sign-off criteria |

---

## Process Flows

### Current State — The Problem
![Current State](diagrams/01_current_state_process_flow.png)

### Future State — The Solution
![Future State](diagrams/02_future_state_process_flow.png)

---

## Key BA Artifacts Demonstrated
- ✅ Problem Statement with quantified business impact
- ✅ Stakeholder mapping
- ✅ As-Is and To-Be process flows (Lucidchart swimlane diagrams)
- ✅ Gap Analysis with MoSCoW prioritisation
- ✅ Business Requirements Document (BRD)
- ✅ Functional and Non-Functional Requirements
- ✅ User Stories in Gherkin format (Given/When/Then)
- ✅ UAT Plan with test cases and sign-off criteria
- ✅ PIPEDA compliance consideration (Canadian privacy law)
- ✅ Risk register with mitigation strategies

---

## Tools Used
- **Documentation:** Markdown / Microsoft Word
- **Process Flows:** Lucidchart (swimlane diagrams)
- **Methodology:** Agile / Scrum
- **Framework:** MoSCoW prioritisation
- **Testing:** UAT with Gherkin acceptance criteria

---

## Project Structure
```
project2-crm-requirements/
├── documents/
│   ├── 01_problem_statement.md
│   ├── 02_gap_analysis.md
│   ├── 03_BRD.md
│   ├── 04_user_stories.md
│   └── 05_uat_plan.md
├── diagrams/
│   ├── 01_current_state_process_flow.png
│   └── 02_future_state_process_flow.png
└── README.md
```

---

## Scenario Context
This is a portfolio project based on a fictional Canadian retail company 
(NorthCart). The business problem, requirements, and deliverables are 
realistic and reflect actual BA work product from similar CRM 
implementation projects.

---

## Author
**Sreekar Koduru**  
Data & Business Analyst | Canadian MSc | Open to Work 🇨🇦  
[LinkedIn](https://www.linkedin.com/in/sreekar-koduru) · 
[GitHub](https://github.com/Sreekar-k12) · 
[Project 1 — E-Commerce Analysis](https://github.com/Sreekar-k12/olist-ecommerce-analysis)