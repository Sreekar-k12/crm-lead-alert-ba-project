# User Stories — CRM Lead Alert System
**Project:** Automated Lead Follow-up Alert Feature  
**Company:** NorthCart Retail (Canada)  
**Author:** Sreekar Koduru, Business Analyst  
**Version:** 1.0  
**Date:** June 2025  

---

## What is a User Story?
A user story captures a requirement from the end user's perspective.
Format: "As a [role], I want [feature] so that [benefit]."
Each story includes acceptance criteria in Gherkin format: Given / When / Then.

---

## Epic: Automated Lead Inactivity Alert System

---

### US-01: Sales Rep Inactivity Alert
**As a** sales representative,  
**I want** to receive an automated email alert when a lead has had no 
activity for 7 days,  
**So that** I can re-engage the lead before it goes cold and is lost to 
a competitor.

**Priority:** Must Have  
**Estimate:** 3 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Alert triggered after 7 days of inactivity
  Given a lead is assigned to a sales rep in the CRM
  And no activity has been logged against the lead for 7 consecutive days
  When the system's daily inactivity check runs
  Then an email alert is sent to the assigned sales rep
  And the email contains the lead name, company, last activity date, and days inactive
  And the alert is delivered within 60 seconds of trigger

Scenario 2: Alert NOT triggered if activity exists
  Given a lead is assigned to a sales rep in the CRM
  And an activity was logged within the last 7 days
  When the system's daily inactivity check runs
  Then no alert is sent to the sales rep

Scenario 3: Alert NOT triggered for closed leads
  Given a lead has a status of "Closed Won" or "Closed Lost"
  When the system's daily inactivity check runs
  Then no alert is sent regardless of inactivity period
```

---

### US-02: Sales Manager Escalation Alert
**As a** sales manager,  
**I want** to receive an escalation alert when a lead has been inactive 
for 14 days despite a 7-day alert being sent,  
**So that** I can intervene and support my team before the lead is 
permanently lost.

**Priority:** Must Have  
**Estimate:** 2 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Manager alert triggered at 14 days
  Given a 7-day inactivity alert was sent to a sales rep
  And the lead has remained inactive for 7 more days (14 days total)
  When the system's daily inactivity check runs
  Then an escalation email is sent to the sales manager
  And the email contains lead details, assigned rep name, and days inactive
  And the email includes a direct link to the lead in the CRM

Scenario 2: Manager alert cancelled if rep acts
  Given a 7-day inactivity alert was sent to a sales rep
  And the rep logs an activity against the lead within 7 days
  When the system's daily inactivity check runs
  Then no escalation alert is sent to the manager
```

---

### US-03: Alert Threshold Configuration
**As a** CRM administrator,  
**I want** to configure alert thresholds per sales team,  
**So that** different teams with different sales cycles can receive 
alerts at appropriate intervals.

**Priority:** Should Have  
**Estimate:** 3 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Admin configures custom threshold
  Given I am logged in as a CRM administrator
  When I navigate to the Alert Configuration settings
  Then I can set the rep alert threshold (default 7 days)
  And I can set the manager alert threshold (default 14 days)
  And I can apply different thresholds per team
  And changes take effect within 1 hour of saving

Scenario 2: Threshold validation
  Given I am configuring alert thresholds
  When I enter a value less than 1 day or more than 90 days
  Then the system displays an error message
  And does not save the invalid threshold
```

---

### US-04: Alert Snooze Feature
**As a** sales representative,  
**I want** to snooze a lead alert for 3, 7, or 14 days,  
**So that** I can acknowledge the alert and plan my follow-up without 
being re-alerted immediately.

**Priority:** Could Have  
**Estimate:** 2 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Rep snoozes an alert
  Given I have received a lead inactivity alert email
  When I click the "Snooze" button in the email
  Then I am presented with snooze options: 3 days, 7 days, 14 days
  And after selecting an option the alert is snoozed for that period
  And no further alerts are sent during the snooze period

Scenario 2: Snooze expires
  Given I have snoozed a lead alert for 7 days
  And no activity has been logged during the snooze period
  When the snooze period expires
  Then a new alert is sent to the sales rep
  And the manager escalation timer resets
```

---

### US-05: Lead Status Auto-Update
**As a** sales representative,  
**I want** the CRM to automatically update a lead's status to "Cold" 
after 7 days of inactivity,  
**So that** my pipeline accurately reflects the health of each lead 
without manual updates.

**Priority:** Should Have  
**Estimate:** 2 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Lead status updated to Cold
  Given a lead has been inactive for 7 consecutive days
  When the inactivity alert is triggered
  Then the lead status is automatically updated to "Cold"
  And the status change is logged in the lead's activity history
  And the timestamp of the status change is recorded

Scenario 2: Lead status reverts when activity logged
  Given a lead has a status of "Cold"
  When the assigned rep logs any activity against the lead
  Then the lead status automatically reverts to "Active"
  And the revert is logged in the lead's activity history
```

---

### US-06: Alert Audit Log
**As a** CRM administrator,  
**I want** all alert events to be logged with timestamps and recipient 
details,  
**So that** I can audit alert activity and identify patterns in lead 
inactivity across the sales team.

**Priority:** Should Have  
**Estimate:** 2 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Alert event logged
  Given an inactivity alert has been triggered
  When the alert email is sent
  Then a log entry is created containing:
    - Lead ID and name
    - Alert type (7-day rep / 14-day manager)
    - Recipient email address
    - Timestamp of alert sent
    - Alert status (sent / failed / snoozed)

Scenario 2: Log accessible to admin
  Given I am logged in as CRM administrator
  When I navigate to the Alert Audit Log
  Then I can filter logs by date range, rep, team, and alert type
  And I can export the log as a CSV file
```

---

### US-07: Weekly Cold Lead Summary
**As a** sales manager,  
**I want** to receive a weekly summary email every Monday morning 
listing all cold leads across my team,  
**So that** I can plan the week's coaching priorities and pipeline 
review meetings.

**Priority:** Could Have  
**Estimate:** 2 story points  

#### Acceptance Criteria:
```gherkin
Scenario 1: Weekly summary sent on Monday
  Given it is Monday at 8:00 AM EST
  When the weekly summary job runs
  Then an email is sent to each sales manager
  And the email lists all leads with "Cold" status
  And leads are grouped by assigned rep
  And each lead shows: lead name, company, days inactive, last activity

Scenario 2: No summary if no cold leads
  Given it is Monday at 8:00 AM EST
  And there are no cold leads in the manager's team
  When the weekly summary job runs
  Then no email is sent to the manager
```

---

### US-08: PIPEDA Compliance
**As a** CRM administrator,  
**I want** all alert emails to comply with Canadian PIPEDA regulations,  
**So that** NorthCart is protected from privacy law violations when 
sending automated communications.

**Priority:** Must Have  
**Estimate:** 1 story point  

#### Acceptance Criteria:
```gherkin
Scenario 1: Alert emails contain required compliance elements
  Given an inactivity alert email is generated
  When the email is sent to a sales rep or manager
  Then the email contains NorthCart's registered business address
  And the email contains a privacy policy link
  And no personal customer data beyond name and company is included
  And all data is stored on Canadian servers
```

---

## Story Summary

| ID | User Story | Priority | Points |
|---|---|---|---|
| US-01 | Sales rep 7-day inactivity alert | Must Have | 3 |
| US-02 | Manager 14-day escalation alert | Must Have | 2 |
| US-03 | Alert threshold configuration | Should Have | 3 |
| US-04 | Alert snooze feature | Could Have | 2 |
| US-05 | Lead status auto-update | Should Have | 2 |
| US-06 | Alert audit log | Should Have | 2 |
| US-07 | Weekly cold lead summary | Could Have | 2 |
| US-08 | PIPEDA compliance | Must Have | 1 |
| | **Total** | | **17 points** |

---

## Definition of Done
A user story is considered complete when:
- [ ] Code developed and peer reviewed
- [ ] Unit tests written and passing
- [ ] Acceptance criteria tested and signed off by BA
- [ ] UAT completed by business stakeholder
- [ ] Documentation updated
- [ ] No critical or high severity bugs open