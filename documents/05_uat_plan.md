# UAT Plan — CRM Lead Alert System
**Project:** Automated Lead Follow-up Alert Feature  
**Company:** NorthCart Retail (Canada)  
**Author:** Sreekar Koduru, Business Analyst  
**Version:** 1.0  
**Date:** June 2025  

---

## 1. Purpose
This User Acceptance Testing (UAT) plan defines the approach, scope, 
test cases, and sign-off criteria for validating the CRM Lead Alert 
System prior to production release.

UAT is the final testing phase where actual business users verify that 
the system meets the documented requirements and is fit for purpose.

---

## 2. UAT Scope

### In Scope
- 7-day inactivity alert to sales rep (US-01)
- 14-day escalation alert to manager (US-02)
- Alert threshold configuration (US-03)
- Lead status auto-update to "Cold" (US-05)
- Alert audit log (US-06)
- PIPEDA compliance elements (US-08)

### Out of Scope for UAT
- Snooze feature (US-04) — deferred to Phase 2
- Weekly summary email (US-07) — deferred to Phase 2
- Performance/load testing — handled by IT
- Security testing — handled by IT

---

## 3. UAT Team

| Role | Name | Responsibility |
|---|---|---|
| UAT Lead | Sreekar Koduru (BA) | Coordinate testing, track defects |
| Business Tester 1 | Sales Representative | Test US-01, US-04, US-05 |
| Business Tester 2 | Sales Manager | Test US-02, US-07 |
| Business Tester 3 | CRM Administrator | Test US-03, US-06, US-08 |
| IT Support | IT Department | Fix defects, support environment |

---

## 4. UAT Environment
- **Environment:** UAT/Staging CRM (separate from production)
- **Test Data:** Synthetic lead data — no real customer data
- **Access:** All testers provisioned with UAT environment credentials
- **Duration:** 5 business days

---

## 5. Entry Criteria
UAT will begin only when ALL of the following are met:
- [ ] All Must Have user stories developed and unit tested
- [ ] UAT environment configured and accessible
- [ ] Test data loaded into UAT environment
- [ ] All testers have received access credentials
- [ ] BA has reviewed and approved test cases

---

## 6. Exit Criteria
UAT will be signed off when ALL of the following are met:
- [ ] All P1 test cases passed
- [ ] Zero Critical or High severity defects open
- [ ] Business testers have signed the UAT sign-off form
- [ ] All defects logged and triaged
- [ ] BA has confirmed all acceptance criteria met

---

## 7. UAT Test Cases

### TC-01: 7-Day Inactivity Alert — Sales Rep
**Related User Story:** US-01  
**Tester:** Sales Representative  
**Priority:** Critical  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Create a new lead in UAT CRM and assign to test rep | Lead created successfully | |
| 2 | Do not log any activity against the lead | Lead remains inactive | |
| 3 | Advance system date by 7 days | Date advances successfully | |
| 4 | Wait for daily inactivity check to run | System check runs at scheduled time | |
| 5 | Check rep's email inbox | Alert email received within 60 seconds | |
| 6 | Verify email content | Email contains lead name, company, last activity date, days inactive | |
| 7 | Verify lead status in CRM | Lead status updated to "Cold" | |

---

### TC-02: 14-Day Manager Escalation Alert
**Related User Story:** US-02  
**Tester:** Sales Manager  
**Priority:** Critical  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Use lead from TC-01 (already 7 days inactive) | Lead exists with Cold status | |
| 2 | Do not log any activity for 7 more days | Lead remains inactive for 14 days total | |
| 3 | Wait for daily inactivity check to run | System check runs | |
| 4 | Check manager's email inbox | Escalation email received | |
| 5 | Verify email content | Email contains lead details, rep name, days inactive, CRM link | |
| 6 | Verify audit log | Log entry created with correct timestamp and recipient | |

---

### TC-03: Alert NOT Sent When Activity Exists
**Related User Story:** US-01  
**Tester:** Sales Representative  
**Priority:** Critical  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Create a new lead and assign to test rep | Lead created | |
| 2 | Log a call activity on day 5 | Activity logged successfully | |
| 3 | Advance system date by 7 days from lead creation | Date advances | |
| 4 | Wait for inactivity check to run | System check runs | |
| 5 | Check rep's email inbox | No alert email sent | |
| 6 | Verify lead status | Lead status remains "Active" | |

---

### TC-04: Alert Threshold Configuration
**Related User Story:** US-03  
**Tester:** CRM Administrator  
**Priority:** High  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Log in as CRM Administrator | Login successful | |
| 2 | Navigate to Alert Configuration settings | Settings page loads | |
| 3 | Change rep alert threshold to 5 days for test team | Setting saved successfully | |
| 4 | Verify change takes effect within 1 hour | New threshold active | |
| 5 | Create a lead and leave inactive for 5 days | Alert sent at 5 days not 7 | |
| 6 | Reset threshold back to 7 days | Default restored | |

---

### TC-05: Invalid Threshold Validation
**Related User Story:** US-03  
**Tester:** CRM Administrator  
**Priority:** Medium  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Navigate to Alert Configuration settings | Settings page loads | |
| 2 | Enter 0 days as rep alert threshold | Error message displayed | |
| 3 | Enter 91 days as rep alert threshold | Error message displayed | |
| 4 | Verify settings not saved | Original threshold unchanged | |

---

### TC-06: Audit Log Verification
**Related User Story:** US-06  
**Tester:** CRM Administrator  
**Priority:** High  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Navigate to Alert Audit Log | Log page loads | |
| 2 | Filter by today's date | Today's alert events shown | |
| 3 | Verify TC-01 alert appears in log | Log entry exists with correct details | |
| 4 | Verify log contains: Lead ID, alert type, recipient, timestamp | All fields present | |
| 5 | Export log as CSV | CSV file downloads successfully | |

---

### TC-07: PIPEDA Compliance Check
**Related User Story:** US-08  
**Tester:** CRM Administrator  
**Priority:** Critical  

| Step | Action | Expected Result | Pass/Fail |
|---|---|---|---|
| 1 | Review alert email from TC-01 | Email accessible | |
| 2 | Verify business address in email footer | NorthCart address present | |
| 3 | Verify privacy policy link in email | Link present and functional | |
| 4 | Verify no personal customer data beyond name and company | No sensitive data in email | |
| 5 | Confirm with IT that data stored on Canadian servers | IT confirmation received | |

---

## 8. Defect Severity Classification

| Severity | Definition | Example | Target Resolution |
|---|---|---|---|
| Critical | System unusable, UAT cannot continue | Alert emails not sending at all | Same day |
| High | Major function broken, workaround exists | Alert sent but content missing | 2 days |
| Medium | Minor function issue, workaround exists | Email formatting issue | 5 days |
| Low | Cosmetic issue, no functional impact | Typo in email subject line | Post-launch |

---

## 9. Defect Log Template

| ID | Test Case | Description | Severity | Reported By | Status | Resolution |
|---|---|---|---|---|---|---|
| DEF-001 | | | | | Open | |

---

## 10. UAT Sign-off

| Role | Name | Decision | Date |
|---|---|---|---|
| Sales Representative | | ☐ Pass ☐ Fail ☐ Conditional | |
| Sales Manager | | ☐ Pass ☐ Fail ☐ Conditional | |
| CRM Administrator | | ☐ Pass ☐ Fail ☐ Conditional | |
| Business Analyst | Sreekar Koduru | ☐ Pass ☐ Fail ☐ Conditional | |
| Project Sponsor | | ☐ Pass ☐ Fail ☐ Conditional | |

---

## 11. UAT Schedule

| Day | Activity |
|---|---|
| Day 1 | Environment setup, access provisioning, test data load |
| Day 2 | Execute TC-01, TC-02, TC-03 (alert scenarios) |
| Day 3 | Execute TC-04, TC-05 (configuration scenarios) |
| Day 4 | Execute TC-06, TC-07 (audit and compliance) |
| Day 5 | Defect fixes verification, sign-off meeting |