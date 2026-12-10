# B6 · Driver Alert Notifications (Directly attacks the moment of misery (BUG-2044: 8-15 min lag, no push) and gives the dispatcher a confirmation loop to replace WhatsApp.), Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)

## 1. The Big Picture
- **Vision:** To eliminate the 10-15 minute gap between a reassigned route and a driver who knows about it, by making every route change reach drivers in seconds, with confirmation on the dispatcher's screen.
- **Press release:** RouteLogic Velocity: Route changes now reach drivers in seconds, not minutes

Until now, a dispatcher who reassigned a route in RouteLogic had to hope the driver noticed. Changes took 10-15 minutes to arrive with no alert, so drivers kept heading the wrong way and dispatchers kept a WhatsApp group running as the real system. With Driver Alert Notifications, every reassignment is pushed to the driver immediately, opens straight to the updated route, and shows the dispatcher who has received it.

"I used to reassign a route and then message the driver myself, just to be sure," said a pilot dispatcher. "Now I can see the driver got it, and I stay in RouteLogic." (Illustrative quote; replace with a real pilot quote.) Dispatchers keep the enterprise depth their company buys, while the daily work finally moves at the speed of the road.
- **Success metric:** Daily time lost to manual workarounds per coordinator, falling from 31 minutes toward the ~9 minutes of two years ago (the hypothesis target is a 30% reduction, to about 22 minutes).  Supporting signal: median time from reassignment to driver delivery, under 30 seconds (target to confirm with engineering), against today's 8-15 minutes.
- **Guardrail:** Coordinator Core Dispatch CSAT must stay at or above 4.1.

## 2. The Details
### User stories
- US1 · Redirect. As a Night-Shift Dispatcher, I want a reassigned route pushed to the driver immediately so that the driver stops driving the wrong way.
- Given I reassign a route, when I confirm, then each affected driver receives one alert within 30 seconds.
- Given the driver taps the alert, then the updated stop list opens, not the old one.
- US2 · Confirm. As a Night-Shift Dispatcher, I want to see each driver’s delivery status so that I don’t have to ask in WhatsApp.
- Each affected driver shows exactly one status: Sent, Delivered, Opened, or Undelivered.
- Status changes appear without a manual refresh, each with a timestamp.
- US3 · Trust failures. As a Night-Shift Dispatcher, I want an unmistakable flag when an alert isn’t delivered so that I call the driver instead of assuming they know.
- Given no delivery 60 seconds after send, then a banner names the driver and shows time since send.
- The flag persists until the status changes or I dismiss it.
### Screens to build
- Screen 1 · Entry point: Dispatch board
- • Driver list with current route and stop count
- • “Reassign route” button on each driver row
- • Status pill showing the last alert state per driver
- • Header counter of undelivered alerts
- Screen 2 · Feature core: Reassign and alert panel
- • From-driver and to-driver selectors, with a summary of stops moved
- • Primary button: “Reassign and alert”
- • Live delivery rows per affected driver (Sent, Delivered, Opened, Undelivered) with elapsed timer
- • Undelivered banner (appears at 60 seconds)
- • Prototype-only controls: “Simulate delivery,” “Simulate driver tap,” “Simulate no signal”
- Screen 3 · Success: Delivery confirmation
- • Driver name and “Opened updated route” status with timestamps
- • Latency readout: reassign time, delivered time, delta in seconds
- • Mini stop list with the changed stops marked
- • “Back to board” button
### Functional requirements
- 1.  Every route reassignment creates one alert per affected driver. No other event creates an alert.
- 2.  An alert reaches Delivered within 30 seconds of reassignment (prototype default: simulated at 3 seconds).
- 3.  Tapping the alert opens the updated stop list for that driver.
- 4.  The dispatcher sees exactly one status per driver at any time: Sent, Delivered, Opened, or Undelivered.
- 5.  An alert not delivered within 60 seconds is marked Undelivered and raises a banner naming the driver.
- 6.  Reassign time, delivered time, and the delta in seconds are logged and shown on Screen 3.
- 7.  Status changes only on a recorded event. Nothing is inferred or assumed.
- 8.  A second reassignment to the same driver before delivery marks the first alert Superseded and starts a new timer.
### Smart behaviors (Situation → Outcome)
- If Dispatcher reassigns a route, then One alert per affected driver, status Sent, timer starts
- If Alert delivered within 30 seconds, then Status Delivered, latency in seconds shown
- If Driver taps the alert, then Status Opened, updated stop list shown
- If No delivery at 60 seconds, then Status Undelivered, banner appears, driver row highlighted, board counter +1
- If Second reassign to same driver before delivery, then First alert Superseded, new timer starts
- If Reassign leaves a driver’s stops unchanged, then No alert sent, inline message “No stops changed”
- If Driver has no registered device, then Alert marked Undelivered immediately, row shows “No device”
- If Delivered but never opened, then Stays Delivered, no escalation in this version
### Technical constraints
- • No external APIs and no real push service. Delivery is simulated with timers.
- • No login or accounts. One hardcoded dispatcher session.
- • useState only. No persistence, no local storage, no routing library. Screens switch by state.
- • Hardcoded mock data: 6 drivers with route and stop data.
- • No generated or AI-written text. All copy and statuses are fixed.

## 3. The Logistics
### Features out
- • Compliance flag alerts (the friction is route changes, and B1 was cut)
- • Fix for dashboard status lag (BUG-2072), tracked as a separate ticket
- • Offline queueing of alerts (BUG-2050 territory)
- • In-app chat or messaging
- • Route optimizer changes
- • ETA or AI-driven alerts (B7 was cut)
- • Alert analytics and configurable alert rules
- • Deferred, not rejected: one-tap “Got it” acknowledgment, changed-stop highlighting, SMS fallback
### Edge cases & safety guard
- • Weak signal (UXR-06): push fails, status becomes Undelivered at 60 seconds, and the dispatcher phones the driver. No SMS fallback in this version.
- • Rapid double reassignment: the earlier alert is Superseded and counts only once.
- • No-op reassignment: no alert is sent, and the dispatcher is told why.
- • Dispatcher leaves the panel mid-send: statuses keep updating and the board pill reflects them.
- • Safety guard: the UI never shows Delivered or Opened without a matching recorded event. It never displays predictions, ETAs, or generated text. Statuses come from a fixed list of four states.
### Decision log
- 1.  Alerts for route changes only. Compliance and other flags are cut. The persona’s misery is reassignment lag, and extra alert types risk fatigue that could push Core Dispatch CSAT below 4.1, on a team of 2 engineers and 4 weeks.
- 2.  Dispatcher-side delivery status is a Must, driver acknowledgment is deferred. The dispatcher needs proof of delivery to stop using WhatsApp. A driver “Got it” tap adds driver effort and isn’t required for that.
### Evals
- 1.  Status accuracy: 100% of 20 scripted scenarios show the correct state, with zero false Delivered or Opened states.
- 2.  Time on task: median time to reassign a route and read the confirmation is 30 seconds or less across 5 test dispatchers, against 8–15 minutes of lag today.
- 3.  Safety trigger: 100% of simulated non-delivery cases raise the Undelivered banner by 60 seconds.

## MoSCoW scope
- **Must:** - Push on every dispatcher reassignment, delivered to the driver within seconds (target under 30s, to be confirmed with engineering). This is the BUG-2044 fix.; - Notification opens the updated route. Tapping it loads the new stop list, so the driver never acts on the stale version.; - Dispatcher-side delivery status per driver (sent, delivered, opened). This is the confirmation loop that replaces "wait for the driver to reply in WhatsApp."; - Undelivered flag on the dispatcher screen if the push isn't delivered within a set time. Without it, a silent failure sends the dispatcher straight back to WhatsApp.; - Latency logging (reassign time to delivered time). Without it you cannot measure the primary metric or make the go/no-go call.
- **Should:** - One-tap "Got it" acknowledgment from the notification, so the dispatcher sees the driver confirmed, not just the device.; - Changed stops highlighted in the updated route, so the driver sees what moved.; - SMS fallback when push is undelivered, covering weak-signal and rural drivers (UXR-06).
- **Could:** - Notification sound and priority tiers (urgent versus routine reassignments); - Batched alerts when several stops change at once; - Per-driver notification preferences and quiet hours; - Dispatcher "resend" button and escalation rules; - iOS parity, if the pilot is Android-first (see assumption below)
- **Won't (now):** - Compliance flag alerts. Different persona friction and a different workflow (B1 was cut).; - Fixing dashboard status lag (BUG-2072). It is a separate defect, and the "in progress an hour after delivery" half of the misery stays open. Track it as its own ticket.; - Offline queueing of alerts (BUG-2050 territory).; - In-app chat or messaging. That is building WhatsApp, not replacing its job.; - Route optimizer changes and ETA or AI-driven alerts (B7 was cut).; - Analytics or reporting on alerts, and configurable alert rules.

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
