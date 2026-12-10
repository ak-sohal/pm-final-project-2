# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | B6 · Driver Alert Notifications (Directly attacks the moment of misery (BUG-2044: 8-15 min lag, no push) and gives the dispatcher a confirmation loop to replace WhatsApp.) |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, - The users are already here. Coordinators use the Dispatch Board (91%) and Optimizer (85%) daily. The gap is that the real dispatching happens in WhatsApp, not that people aren't using RouteLogic.
- The Feature (B6 Driver alert notifications) only works if behavior shifts inside the workflow. Success means dispatchers reassign and confirm in-app instead of texting, which maps directly to the primary metric (31 min of workaround time toward about 22).
- It's the leading indicator. Churn (4 of 5 accounts cite complexity) and NPS (-12) lag, and a 4-week, 3-account pilot can't move them. Engagement can, and it should pull retention along.
- The window is now. The WhatsApp habit is still reversible.
- **Target audience:** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)

## Launch Tier
- **M, Targeted**, Reach: narrow. It targets coordinators and dispatchers at 3 pilot accounts, a handful of users, so L or XL would over-invest in a 4-week pilot.
Revenue impact: indirect and still unproven. B6 protects renewals in at-risk enterprise accounts (4 of 5 cite complexity), but the pilot can't show revenue effect yet, so a press-led launch would promise more than you can prove.
Risk of silence: real, which rules out S. The feature only works if dispatchers change habit (stop using WhatsApp). With no outreach, they won't know to look for the delivery status, and adoption stalls.

What M looks like: CS-led onboarding at the 3 accounts, a short in-app notice, and a one-page how-to for dispatchers and ops managers.

## Channels
1. **Owned: In-app announcement on the Dispatch Board - Dispatchers are in the board all shift (91% daily use), so the message lands at the moment of reassignment and points to the delivery status.**
2. **Owned: CS-led walkthrough at shift start - A 15-minute live demo during the night shift, run by your CS lead, tackles the habit change directly (use RouteLogic, not WhatsApp).**
3. **Owned: Email and one-pager to ops managers - Managers are the renewal buyers and can set the expectation that dispatch confirmation happens in-app.**

## Enablement & Assets
- Dispatcher one-pager: a 1-page how-to showing reassign, status, and what to do on an Undelivered flag.
- Demo script and short screen recording for CS to use at shift start.
- In-app announcement copy (a short banner plus a link to the one-pager).
- Ops manager email with the before-and-after story (10-15 minute lag versus seconds) and the pilot ask.
- Support FAQ and known-limits sheet.
- Pilot tracker: a simple sheet for workaround time and in-app reassignment share, tied to your primary metric.

## Ownership, Budget & Timeline
- **Ownership & budget:** PM owns Pilot goals, metrics, go/no-go call
CS lead owns Demo script, shift-start walkthroughs, weekly check-ins
Designer owns In-app announcement and one-pager design
Engineer 1 owns Alert latency logging, pilot tracker data
CS leads and Engineer 2 reviews Support FAQ and known-limits sheet
PM owns, sent by CS Lead Ops manager email
- **Timeline:** Phase 1 · Beta (pilot weeks 1-4, 3 accounts)

Week 0: assets ready (one-pager, demo script, FAQ, in-app copy).
Week 1: shift-start demos at all 3 accounts, in-app notice live.
Weeks 2-4: weekly CS check-ins, tracking workaround time and in-app reassignment share.

Phase 2 · Launch moment (GA, weeks 5-8)

Week 5: go/no-go review against the hypothesis (about a 30% cut in workaround time, guardrails held).
Weeks 5-6: if go, roll out to remaining accounts with the same channels, plus ops manager email.
Optional: reassess the tier at this point (M to L) if pilot results are strong.

Phase 3 · Post-launch (week 8 onward)

Review CSAT guardrails (Core Dispatch at or above 4.1, Reporting at or above 4.5).
Collect pilot quotes for sales use.
Feed results into the backlog (B3 Shift Handoff Wizard, and the BUG-2072 status-lag fix).

## Success Metrics
- **Metrics:** - In-app reassignment confirmation rate: share of reassignments confirmed in RouteLogic (status Delivered or Opened) rather than via WhatsApp. This is the direct measure of deepened adoption. Set a baseline in week 1 and a target with your team.
- Daily time lost to manual workarounds: from 31 min toward about 22 (a 30% cut). This is the primary metric.
- Median reassign-to-delivered time: under 30 seconds, against 8-15 minutes today. This is the supporting signal.
- **Bad signal to watch for:** Alerts are delivered and opened, but workaround time doesn't fall. That means dispatchers see the feature but still run WhatsApp alongside it, so the habit hasn't changed.  Other warnings:  Core Dispatch CSAT drops below 4.1 (alert fatigue). A high Undelivered rate, which erodes trust and sends dispatchers back to texting.
- **Likely post-launch decision:** Scale to GA with fixes, not an unconditional go. Latency should improve, but the "in progress an hour after delivery" half of the misery (BUG-2072) stays open, so trust in the board will lag. Expect to scale B6, then prioritize the status-lag fix as the next investment. If workaround time doesn't move, pivot rather than kill, because the problem is real but the fix is incomplete.
