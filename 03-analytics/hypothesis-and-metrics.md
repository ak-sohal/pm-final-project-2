# Hypothesis & Success Metrics (Module 3)

## Pre-work · Hypothesis check
- **Role , who you are solving for (from M2):** The Night-Shift Dispatcher (A fleet dispatcher at a mid-size 3PL who reassigns routes and monitors driver progress in real time.)
- **Goal , what this user is ultimately trying to achieve:** Redirect drivers instantly and trust the dashboard to show what is actually happening on the road
- **Friction / moment of misery , the specific pain blocking their goal:** A reassigned route takes 10-15 minutes to reach the driver, who drives the wrong way, and a stop shows "in progress" an hour after delivery, so the team runs a WhatsApp group as the real system
- **Current workaround , the external tool or manual process they rely on (M2):** WhatsApp group (the "real system" for route changes and driver status)
Phone calls or texts to individual drivers when a change is urgent.
Manual notes or a side tracker to remember what has really been delivered (inferred, not stated in the research)
- **Problem Hook , your one-sentence framing of the business crisis (M1):** We must solve the loss of enterprise accounts to leaner, faster rivals by addressing the daily friction that forces frontline coordinators to abandon RouteLogic for spreadsheets, texts, and workarounds when speed matters most.
- **Value Proposition , the outcome your initiative promised to deliver (M1):** For frontline coordinators at enterprise fleets, we will deliver a fast, streamlined core experience that makes everyday routing and updates take seconds instead of minutes, without removing the enterprise depth because leaner rivals are winning renewals and demos on speed right now, and every month of workarounds erodes data quality and loyalty in our largest accounts.

## Read your data snapshots
- **Does the funnel data confirm your M2 friction point, or does it tell a different story? Note where the numbers align with the qualitative pain you found and where they diverge.:** _(not filled in)_
- **Do the retention patterns align with the workaround your M2 persona used to find content? Note what the Mo. 0→1 drop suggests about the onboarding experience your persona described as frustrating.:** _(not filled in)_
- **Does the LTV gap and the content mix (61% trending for Wanderers) confirm the moment of misery your persona described? Note which segment your persona is in and whether the data confirms their pain.:** _(not filled in)_
- **Does the low adoption confirm your persona is burdened by tools they don’t use? Note whether the low scheduling adoption (42%) for coordinators matches your M2 moment of misery.:** Only partly, and it points somewhere different from what I had assumed.

The persona's core tools are heavily used. Coordinators are at 91% on the Live Dispatch Board and 85% on the Route Optimizer. The Night-Shift Dispatcher isn't ignoring RouteLogic. 
They are forced to use it as the system of record while running WhatsApp alongside it. High adoption plus a workaround is consistent with the misery moment: they use it because they must, not because it works.
Unused features are real but secondary. Coordinators barely touch Financial Reporting (8%) and AI Predictive ETAs (23%). That fits UXR-04 ("5% of it") and UXR-11 (buried actions), but low adoption alone doesn't prove a burden. It only becomes one if those features clutter the path to the core actions (BUG-2079). This data doesn't show that.
The data shifts the emphasis. The strongest evidence for the persona is core reliability and trust (sync lag), not feature bloat. Your strategy of "stripping away legacy noise" should be framed as a second driver, with sync trust as the first.

Does 42% scheduling adoption match the moment of misery?
No, not on current evidence. The misery is dispatch propagation and status trust, and nothing in the interviews or bug reports mentions scheduling. Two readings are possible, and neither is proven:

- Coordinators schedule elsewhere (spreadsheets, WhatsApp), which would extend the workaround pattern.
- Scheduling simply isn't a coordinator job, since managers sit at 79%.
- **Does the workflow data match the manual process or hack you documented in M2? Note whether the specific drop-offs or time gaps explain why your persona avoids the digital tool.:** Partly. It confirms the pattern of abandoning the tool, but it points to different steps than the ones I documented.
What I documented: a dispatch and sync hack (reassign, post to WhatsApp, wait for confirmation, ignore the dashboard). That sits mostly in stages 1-3 of this funnel.
What the data shows: the biggest time gaps and drop-offs sit later in the workflow, in compliance, handoff, and reporting.
- **Look at the CSAT heatmap. Which specific cell most directly maps to your persona’s friction? Note how the NPS trend justifies the urgency of your M1 Problem Hook.:** - Compliance (2.2, Weak): the lowest coordinator score tied to a daily workflow, matching Snapshot 2's 14.6-minute step and the 71% to 48% drop-off.
- Scheduling (2.6, Weak): consistent with Snapshot 1's 42% adoption, but still not linked to any interview.

## Step 3 · Craft your hypothesis
- **Qualitative evidence (from M2) , quote the specific friction / moment of misery for your persona:** UXR-02: "I reassign a route and the driver doesn't see it for ten, fifteen minutes... We keep a WhatsApp group as the real system." UXR-09: "I can't trust the board."
- **Quantitative evidence (from M3) , name the metric or data point that confirms the pain; cite the number:** Coordinator NPS fell from +18 to -12. Daily time lost to workarounds rose from ~9 to 31 min. Route assignment runs 8.2 min vs. a 4.0 benchmark (+4.2). The Velocity pilot showed +34% assign speed. Gap: no snapshot measures sync lag directly.
- **Persona , role, goal, and the friction you confirmed in the reconciliation steps:** Night-Shift Dispatcher at a mid-size 3PL. Goal: redirect drivers instantly and trust the board. Confirmed friction: slow route assignment and stale, untrusted status, which push work into WhatsApp.
- **Problem you are solving , one sentence describing the specific friction this initiative removes:** Dispatchers lose minutes on slow assignment and cannot trust what the board shows, so they run the real work off-platform.
- **Strategic outcome , what behaviour change do you expect, and how does it map to retention / revenue / churn?:** Dispatchers keep reassignment and status inside RouteLogic, which restores data quality and the speed story. Expected effect: less complexity-driven churn (4 of 5 accounts now cite it) and protected renewals.
- **Primary success metric (initiative signal) , the leading indicator that tells you the gap is closing:** Daily time lost to manual workarounds, from 31 min toward ~9 min (the level two years ago). Supporting signal: median route-assign time moving from 8.2 toward the 4.0 benchmark.
- **Guardrail metric (product signal) , the metric that must NOT drop; it protects your existing base:** Core Dispatch CSAT must stay at or above 4.1 for coordinators. Manager Reporting CSAT (4.5) must also hold, so enterprise depth isn't degraded.
- **Decision window , how much time or data before you scale, pivot, or kill? minimum threshold to proceed?:** 90-day pilot (proposed) with a small set of enterprise accounts. Scale if workaround time drops at least 30% and guardrails hold. Pivot if assign speed improves but workaround time doesn't. Kill if neither moves.
- **Draft your full hypothesis sentence , one to three sentences; quote the metric, name the persona, name the outcome:** Based on interview evidence that dispatchers run WhatsApp as "the real system" because reassignments take 10-15 minutes and the board can't be trusted (UXR-02, UXR-09), and data showing coordinator NPS falling from +18 to -12, daily workaround time rising from ~9 to 31 minutes, and route assignment running 4.2 minutes over benchmark, I believe that solving slow route reassignment and untrustworthy driver status for the Night-Shift Dispatcher will result in dispatch and status work moving back into RouteLogic, reducing complexity-driven churn in enterprise accounts, as measured by a 30% reduction in daily time lost to manual workarounds (from 31 minutes toward 22). I will protect Core Dispatch CSAT for coordinators (at or above 4.1) and manager Reporting CSAT (at or above 4.5) and will make a go/no-go decision after a 90-day pilot with a small set of enterprise accounts.
