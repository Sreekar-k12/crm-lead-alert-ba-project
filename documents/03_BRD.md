# Business Requirements Document (BRD)
## CRM Lead Alert System — NorthCart Retail

| Field | Details |
|---|---|
| **Project Name** | CRM Automated Lead Alert System |
| **Company** | NorthCart Retail (Canada) |
| **Author** | Sreekar Koduru, Business Analyst |
| **Version** | 1.0 |
| **Date** | June 2025 |
| **Status** | Draft |

---

## 1. Executive Summary
NorthCart Retail's sales team is losing an estimated $2.6M in annual revenue 
due to leads going cold without automated follow-up alerts. This document 
defines the business requirements for an automated lead inactivity alert 
system to be implemented within the existing CRM platform.

The solution will automatically detect leads with no activity for 7+ days 
and notify the assigned sales representative and their manager, enabling 
timely re-engagement before leads are permanently lost.

---

## 2. Business Objectives
1. Reduce lead cold rate from 20% to 5% within 90 days of launch
2. Ensure zero leads go uncontacted for more than 7 days without an alert
3. Improve sales rep pipeline visibility without additional manual effort
4. Enable managers to monitor team pipeline health in real time
5. Recover an estimated $390,000 in annual revenue in the first year

---

## 3. Scope

### In Scope
- Automated 7-day lead inactivity detection
- Email alert to assigned sales representative
- Email alert to sales manager at 14 days
- Configurable alert thresholds (7/14/30 days)
- Lead status auto-update on alert trigger
- Alert event audit log

### Out of Scope
- AI-powered lead scoring
- Integration with external marketing platforms
- Mobile app push notifications
- Changes to existing CRM data model
- Reporting dashboard (Phase 2)

---

## 4. Stakeholders

| Stakeholder | Role | Responsibility |
|---|---|---|
| Sales Representatives | Primary User | Receive and act on alerts |
| Sales Manager | Secondary User | Monitor team pipeline, receive 14-day alerts |
| CRM Administrator | System Owner | Configure alert rules and thresholds |
| IT Department | Technical Owner | Implement and test the feature |
| Finance Team | Informed | Track revenue impact post-launch |
| Business Analyst | Requirements Owner | Document and validate requirements |

---

## 5. Current State
Refer to: `diagrams/01_current_state_process_flow.png`

Sales reps manually check their CRM pipeline for inactive leads. There is 
no automated mechanism to detect or flag lead inactivity. Managers review 
pipeline health once per week in a manual meeting. Leads that go cold 
between weekly reviews are not identified until the following week — 
by which time the prospect may have engaged a competitor.

---

## 6. Future State
Refer to: `diagrams/02_future_state_process_flow.png`

The CRM system will automatically monitor lead activity. When no activity 
is detected for 7 consecutive days, the system triggers an email alert to 
the assigned sales representative. If the lead remains inactive for 14 days, 
a second alert is sent to the sales manager. All alert events are logged 
with timestamps for audit purposes.

---

## 7. Functional Requirements

| ID | Requirement | Priority | Source |
|---|---|---|---|
| FR-01 | System shall detect leads with no activity for 7 consecutive days | Must Have | Sales Team |
| FR-02 | System shall send automated email alert to assigned rep upon 7-day inactivity | Must Have | Sales Team |
| FR-03 | System shall send automated email alert to sales manager upon 14-day inactivity | Must Have | Sales Manager |
| FR-04 | Alert email shall include: lead name, company, last activity date, assigned rep, days inactive | Must Have | Sales Manager |
| FR-05 | System shall allow CRM admin to configure alert thresholds (7/14/30 days) per team | Should Have | CRM Admin |
| FR-06 | System shall automatically update lead status to "Cold" after 7 days of inactivity | Should Have | Sales Team |
| FR-07 | System shall log all alert events with timestamp, lead ID, and recipient | Should Have | IT/Audit |
| FR-08 | Sales rep shall be able to snooze an alert for 3/7/14 days | Could Have | Sales Team |
| FR-09 | System shall provide a summary email to manager every Monday with all cold leads | Could Have | Sales Manager |

---

## 8. Non-Functional Requirements

| ID | Requirement | Priority |
|---|---|---|
| NFR-01 | Alert emails shall be delivered within 60 seconds of trigger | Must Have |
| NFR-02 | System shall handle up to 10,000 leads simultaneously without performance degradation | Must Have |
| NFR-03 | Alert configuration changes shall take effect within 1 hour | Should Have |
| NFR-04 | System shall maintain 99.9% uptime during business hours (8am–6pm EST) | Must Have |
| NFR-05 | All alert data shall be retained for 12 months for audit purposes | Should Have |
| NFR-06 | System shall comply with Canadian PIPEDA data privacy regulations | Must Have |

---

## 9. Assumptions & Constraints

### Assumptions
- The existing CRM platform supports webhook or scheduler-based automation
- Sales reps have active email addresses configured in the CRM
- Lead activity is defined as: email sent, call logged, meeting scheduled, or note added
- CRM administrator has access to configure automation rules

### Constraints
- Implementation must not require changes to the existing CRM data model
- Solution must be delivered within 8 weeks
- Budget is limited to CRM configuration — no new software purchases
- Must comply with Canadian PIPEDA privacy regulations

---

## 10. Dependencies
- CRM platform must support scheduled automation (confirm with IT)
- Email server configuration must support automated sending
- Sales team must complete CRM data hygiene before go-live

---

## 11. Risks

| Risk | Likelihood | Impact | Mitigation |
|---|---|---|---|
| CRM platform does not support automation | Low | High | Confirm technical feasibility with IT in Week 1 |
| Low adoption by sales reps | Medium | High | Training session + champion rep program |
| Alert fatigue — reps ignore alerts | Medium | Medium | Configurable thresholds + snooze feature |
| Data quality issues in CRM | High | Medium | Data cleanup sprint before go-live |

---

## 12. Sign-off

| Role | Name | Signature | Date |
|---|---|---|---|
| Business Analyst | Sreekar Koduru | | June 2025 |
| Sales Manager | | | |
| IT Lead | | | |
| Project Sponsor | | | |

---

## Appendix
- Appendix A: Current State Process Flow — `diagrams/01_current_state_process_flow.png`
- Appendix B: Future State Process Flow — `diagrams/02_future_state_process_flow.png`
- Appendix C: Gap Analysis — `documents/02_gap_analysis.md`
- Appendix D: User Stories — `documents/04_user_stories.md`
- Appendix E: UAT Plan — `documents/05_uat_plan.md`