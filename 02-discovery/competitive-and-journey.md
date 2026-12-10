# Competitive Analysis & Journey Map (Module 2)

## Responses
- **Role, who are you solving for? (the specific user segment or profile):** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)
- **Goal, what is this user ultimately trying to achieve?:** Redirect drivers instantly and trust the dashboard to show what is actually happening on the road
- **Friction, the main barrier (moment of misery) stopping them from succeeding:** A reassigned route takes 10-15 minutes to reach the driver, who drives the wrong way, and a stop shows "in progress" an hour after delivery, so the team runs a WhatsApp group as the real system
- **External tools, the outside platforms or tools the user is forced to use:** WhatsApp group (the "real system" for route changes and driver status)
Phone calls or texts to individual drivers when a change is urgent.
Manual notes or a side tracker to remember what has really been delivered (inferred, not stated in the research)
- **The process, the 3 to 5 manual steps the user takes to get the job done:** - Reassign the route in RouteLogic so the record is correct.
- Post the change in the WhatsApp group, or message the driver directly, because the app takes 8-15 minutes to propagate it and sends no push notification.
- Wait for the driver to confirm in chat, since the dashboard cannot show whether they received it.
- Ignore the dashboard's stop status and track real progress from driver texts instead.
- Reconcile later by correcting or updating RouteLogic, or leaving it stale.
- **Core frustration, the exact moment the process feels most “broken”:** The moment a driver is already heading the wrong way on a stale route, or the dispatcher sees a stop marked "in progress" that was delivered an hour ago and realizes the board can't be trusted
- **The evidence, a specific quote or behavior from the research that proves this:** - UXR-02: "We keep a WhatsApp group as the real system."
- UXR-09: "I can't trust the board."
- BUG-2044 (Critical): reassignments take 8-15 minutes with no push notification.
- BUG-2072 (Medium): status lags 20-60 minutes, showing completed stops as "in progress."
- **Your journey map, a shareable link, or the map file you committed (e.g. journey-map.html):** 02-discovery/night_shift_dispatcher_future_state_journey.png
