# Gap Analysis — CRM Lead Alert System
**Project:** Automated Lead Follow-up Alert Feature  
**Company:** NorthCart Retail (Canada)  
**Author:** Sreekar Koduru, Business Analyst  
**Date:** June 2025  

---

## Purpose
This gap analysis compares the current state (as-is) lead management process 
with the desired future state (to-be) to identify gaps and justify the 
proposed CRM Lead Alert System.

---

## Gap Analysis Table

| # | Area | Current State (As-Is) | Future State (To-Be) | Gap | Business Impact |
|---|---|---|---|---|---|
| 1 | Lead Inactivity Detection | No automated detection — manual checking only | System automatically detects leads with no activity for 7+ days | No alert mechanism exists | Leads go cold undetected, costing ~$2.6M annually |
| 2 | Sales Rep Notification | Rep must manually check CRM pipeline daily | Rep receives automated email/SMS alert after 7 days of inactivity | No automated notification to rep | Rep unaware of cold leads until weekly review |
| 3 | Manager Visibility | Manager reviews pipeline manually once per week | Manager receives alert after 14 days + real-time dashboard view | No real-time visibility for manager | Manager cannot intervene proactively |
| 4 | Alert Configuration | No alert settings exist in CRM | Configurable thresholds per team (7/14/30 days) | No configurability | One-size approach doesn't fit all sales teams |
| 5 | Lead Status Tracking | Lead status updated manually by rep | System auto-updates lead status based on activity | Manual status updates prone to error | Inaccurate pipeline data for forecasting |
| 6 | Reporting | Weekly manual pipeline report by manager | Real-time cold lead dashboard with drill-down by rep and region | No real-time reporting | Delayed decision-making on pipeline health |
| 7 | Audit Trail | No record of when leads went cold | System logs all alert events with timestamps | No accountability trail | Cannot identify patterns in lead loss |

---

## Priority Matrix

| Gap # | Business Impact | Implementation Effort | Priority |
|---|---|---|---|
| 1 | High | Medium | P1 — Must Have |
| 2 | High | Low | P1 — Must Have |
| 3 | High | Medium | P1 — Must Have |
| 4 | Medium | Low | P2 — Should Have |
| 5 | Medium | Medium | P2 — Should Have |
| 6 | Medium | High | P3 — Could Have |
| 7 | Low | Low | P2 — Should Have |

---

## MoSCoW Summary

### Must Have (P1)
- Automated 7-day inactivity detection
- Email alert to sales rep
- Manager notification at 14 days

### Should Have (P2)
- Configurable alert thresholds
- Automatic lead status updates
- Alert event audit trail

### Could Have (P3)
- Real-time pipeline dashboard
- SMS alerts in addition to email
- Regional drill-down reporting

### Won't Have (this release)
- AI-powered lead scoring
- Integration with external marketing platforms
- Mobile app notifications

---

## Conclusion
The primary gap is the complete absence of automated lead inactivity detection 
and notification in the current CRM. Addressing P1 gaps alone is estimated to 
reduce the cold lead rate by 15% within 90 days, recovering approximately 
$390,000 in annual revenue based on current pipeline data.