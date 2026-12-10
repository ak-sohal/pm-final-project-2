# Persona & Future-State Journey, Module 2

- **Scenario:** RouteLogic Velocity (B2B)

## Persona
- **Role:** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)
- **Goal:** Redirect drivers instantly and trust the dashboard to show what is actually happening on the road
- **Friction:** A reassigned route takes 10-15 minutes to reach the driver, who drives the wrong way, and a stop shows "in progress" an hour after delivery, so the team runs a WhatsApp group as the real system

## Current workaround (the status quo to beat)
- **External tools:** 
- WhatsApp group (the "real system" for route changes and driver status)
- Phone calls or texts to individual drivers when a change is urgent.
- Manual notes or a side tracker to remember what has really been delivered (inferred, not stated in the research)
- **The process:** 
- Reassign the route in RouteLogic so the record is correct.
- Post the change in the WhatsApp group, or message the driver directly, because the app takes 8-15 minutes to propagate it and sends no push notification.
- Wait for the driver to confirm in chat, since the dashboard cannot show whether they received it.
- Ignore the dashboard's stop status and track real progress from driver texts instead.
- Reconcile later by correcting or updating RouteLogic, or leaving it stale.
- **Core frustration:** The moment a driver is already heading the wrong way on a stale route, or the dispatcher sees a stop marked "in progress" that was delivered an hour ago and realizes the board can't be trusted
- **The evidence:** 
- UXR-02: "We keep a WhatsApp group as the real system."
- UXR-09: "I can't trust the board."
- BUG-2044 (Critical): reassignments take 8-15 minutes with no push notification.
- BUG-2072 (Medium): status lags 20-60 minutes, showing completed stops as "in progress."

## Future-state journey map
1. Redirect

User Action: Reassigns route from the home screen -> change reaches driver in seconds.
Internal State: Confident, in control -> no need to chase drivers by text.
Pain Point Addressed: Instant push replaces 8-15 minute lag -> drivers stop driving the wrong way.

2. Confirm

User Action: Sees driver acknowledgment on dashboard -> no WhatsApp follow-up needed.
Internal State: Reassured -> attention stays free for the next disruption.
Pain Point Addressed: Missing confirmation loop closed -> dispatcher knows the driver saw the change.

3. Monitor

User Action: Watches drivers mark delivered in one tap -> board matches the road.
Internal State: Trusting the board -> stops cross-checking driver texts.
Pain Point Addressed: 20-60 minute status lag removed -> no stale "in progress" stops.

4. Close Out

User Action: Handles exceptions from one screen -> enterprise depth stays accessible, not in the way.
Internal State: Calm, efficient -> RouteLogic becomes the real system, not the record.
Pain Point Addressed: Double entry and reconciliation end -> clean data feeds executive reporting.

## Competitive advantages
1) Single source of truth: One entry replaces WhatsApp plus RouteLogic -> no drift or reconciliation.
2) Closed confirmation loop: Delivery receipts replace missed chat messages -> certainty during live disruptions.
3) Reporting-ready data: Every action is captured automatically -> texts can't power compliance or executive reporting.
