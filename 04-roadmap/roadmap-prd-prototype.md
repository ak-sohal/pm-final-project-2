# Feature Roadmap, Module 4 · RouteLogic Velocity

**Team:** 2 engineers + 1 designer + 1 CS lead

## Strategic anchors
- **Persona:** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)
- **Primary metric:** Daily time lost to manual workarounds, from 31 min toward ~9 min (the level two years ago). Supporting signal: median route-assign time moving from 8.2 toward the 4.0 benchmark.
- **Moment of misery:** A reassigned route takes 10-15 minutes to reach the driver, who drives the wrong way, and a stop shows "in progress" an hour after delivery, so the team runs a WhatsApp group as the real system
- **Guardrail:** Core Dispatch CSAT must stay at or above 4.1 for coordinators. Manager Reporting CSAT (4.5) must also hold, so enterprise depth isn't degraded.

## Scoring
| Feature | Value | Effort | Quadrant | Decision | Rationale |
|---|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 3 | 3 | Time Sinker | Cut | Biggest time gap (+11.6 min), but it's compliance, not dispatch, and pre-fill logic is too heavy for 2 engineers and 4 weeks. |
| B2 Smart Daily Report Auto-Fill | 2 | 4 | Time Sinker | Cut | The report step is not the persona's friction, and AI auto-fill carries accuracy risk. |
| B3 Shift Handoff Wizard | 3 | 2 | Fill-In | Later | Night-shift context likely moves by text at handoff (inferred), and it saves 6.8 min, but it isn't the core friction. |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut | A rebuild that is far too big for the pilot, and the persona works at a desk, so mobile mainly helps drivers. |
| B5 Step Progress Indicator | 1 | 1 | Fill-In | Later | Cheap, but cosmetic. It doesn't touch lag, trust, or workaround minutes. |
| B6 Driver Alert Notifications | 5 | 2 | Quick Win | Now | Directly attacks the moment of misery (BUG-2044: 8-15 min lag, no push) and gives the dispatcher a confirmation loop to replace WhatsApp. |
| B7 Contextual AI ETA Display | 2 | 2 | Fill-In | Cut | AI adoption is 11% and coordinator CSAT is 2.4, so surfacing it adds noise and risks the 4.1 Core Dispatch guardrail. |
| B8 Fleet Analytics Manager View | 1 | 5 | Time Sinker | Cut | A manager feature when Reporting CSAT is already 4.5. Building it adds risk to the guardrail and nothing for the persona. |
| B9 Compliance Audit Trail Export | 1 | 3 | Time Sinker | Cut | A Sales/regulatory ask with no link to workaround time. |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Next | Fixes onboarding (BUG-2090), not the persona's daily friction, and moves no primary metric. |

## Roadmap
### NOW, Pilot (4 weeks, 3 accounts)
- **B6 Driver Alert Notifications**, Directly attacks the moment of misery (BUG-2044: 8-15 min lag, no push) and gives the dispatcher a confirmation loop to replace WhatsApp.

### NEXT, GA Release (weeks 5-8)
- **B10 In-App Coordinator Training**, Fixes onboarding (BUG-2090), not the persona's daily friction, and moves no primary metric.

### LATER, backlog
- **B3 Shift Handoff Wizard**, Night-shift context likely moves by text at handoff (inferred), and it saves 6.8 min, but it isn't the core friction.
- **B5 Step Progress Indicator**, Cheap, but cosmetic. It doesn't touch lag, trust, or workaround minutes.

### ✂ Cut List
- **B1 One-Click Compliance Checklist**, Biggest time gap (+11.6 min), but it's compliance, not dispatch, and pre-fill logic is too heavy for 2 engineers and 4 weeks.
- **B2 Smart Daily Report Auto-Fill**, The report step is not the persona's friction, and AI auto-fill carries accuracy risk.
- **B4 Mobile-First Coordinator Dashboard**, A rebuild that is far too big for the pilot, and the persona works at a desk, so mobile mainly helps drivers.
- **B7 Contextual AI ETA Display**, AI adoption is 11% and coordinator CSAT is 2.4, so surfacing it adds noise and risks the 4.1 Core Dispatch guardrail.
- **B8 Fleet Analytics Manager View**, A manager feature when Reporting CSAT is already 4.5. Building it adds risk to the guardrail and nothing for the persona.
- **B9 Compliance Audit Trail Export**, A Sales/regulatory ask with no link to workaround time.
