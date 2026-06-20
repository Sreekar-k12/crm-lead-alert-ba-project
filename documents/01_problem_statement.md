# Problem Statement — CRM Lead Alert System
**Project:** Automated Lead Follow-up Alert Feature  
**Company:** NorthCart Retail (Canada)  
**Author:** Sreekar Koduru, Business Analyst  
**Date:** June 2025  

---

## Business Problem
NorthCart's sales team is losing potential deals due to the absence of an 
automated lead follow-up alert system in the current CRM platform. 

When a prospect is added to the CRM, there is no mechanism to notify the 
assigned sales representative if no contact has been made within a defined 
timeframe. As a result, leads go cold without the sales team's awareness, 
directly impacting revenue conversion rates.

---

## Business Impact
| Metric | Estimate |
|---|---|
| Average leads added per week | 50 |
| Estimated leads going cold per week | 10 (20%) |
| Average deal value | $5,000 CAD |
| Estimated weekly revenue at risk | $50,000 CAD |
| Estimated annual revenue at risk | $2,600,000 CAD |

---

## Root Cause
The current CRM (SalesForce) does not have automated alerting configured 
for lead inactivity. Sales reps rely on manual checking of their lead 
pipeline — an inconsistent and error-prone process.

---

## Proposed Solution
Implement an automated lead inactivity alert system within the existing 
CRM that:
- Notifies sales reps when a lead has had no activity for 7 days
- Notifies sales managers when a lead has had no activity for 14 days
- Provides a dashboard view of all cold leads by rep and region
- Allows configurable alert thresholds per team

---

## Stakeholders
| Name | Role | Interest |
|---|---|---|
| Sales Representatives | Primary users | Receive alerts, act on leads |
| Sales Manager | Secondary user | Monitor team pipeline health |
| CRM Administrator | Technical | Configure and maintain alerts |
| IT Department | Technical | Implement the feature |
| Finance Team | Informed | Track revenue impact |

---

## Success Criteria
- Zero leads go uncontacted for more than 7 days without an alert being sent
- Sales rep adoption rate above 80% within 30 days of launch
- 15% reduction in lead cold rate within 90 days of launch
- Average response time to cold lead alert under 24 hours