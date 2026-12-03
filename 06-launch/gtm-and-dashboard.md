# GTM Launch Plan, RouteLogic (B2B)

| Field | Value |
|---|---|
| Feature | One-Click Compliance Checklist |
| Goal | Engagement |
| Launch tier | M, Targeted |

## Goal & Audience
- **Goal:** Engagement, This is an improvement to a workflow existing customers already use, not a new product entering the market. The problem is adoption: only 48% of coordinators complete compliance in RouteLogic, and the rest work around it. Deepening use among current accounts is what moves the completion rate and, over time, protects renewals.
- **Target audience:** Primary: Fleet Coordinators at existing enterprise accounts, starting with the 3 pilot accounts and then accounts flagged as at risk at renewal. They do the compliance step every shift and feel the 14.6-minute pain. Secondary: Ops Managers at those accounts, who buy RouteLogic and need to know faster compliance won't weaken their audit records.

## Launch Tier
- **M, Targeted**, The reach is narrow: Fleet Coordinators at existing accounts, starting with 3 pilot accounts. The revenue impact is indirect but real, because 4 of 5 churned accounts cite complexity, and a better compliance flow protects renewals. A multi-channel or press launch would be wasted on an improvement to a workflow people already use. But launching silently is a risk too: coordinators who don't notice the new flow will stay on WhatsApp, and managers who aren't told how the records are protected may push back on the pre-filled answers. Focused in-app and account-manager communication reaches both groups.

## Channels
1. **Owned: In-app prompt on the "Compliance checks due" card: a short " New: one-screen checklist" introduction the first time coordinators open it. It reaches them at the exact moment of misery.**
2. **Owned: Account manager briefings for Ops Managers at the pilot accounts: what changes, and how flagged pre-filled answers and the "failed checks never carried over" rule keep records audit-ready.**
3. **Earned: Pilot coordinators as champions: share their real time savings (for example, "compliance done in 5 minutes") with coordinators at other accounts, through CS calls and a short customer story.**

## Enablement & Assets
- For CS and account managers: a one-page explainer and a short FAQ on accuracy and the audit trail.
- For Support: a guide covering "why isn't this check pre-filled?" (it failed last shift or the vehicle is new) and the fast-submit confirmation.
- In-app: the introduction prompt and release notes.
- Video: a 60-second demo using the prototype.
- Timing: brief Support before the pilot starts.

## Ownership, Budget & Timeline
- **Ownership & budget:** PO/PM own the plan, the experiment read-out and the go/no-go decision, as PM. The CS lead owns the account manager briefings, the Ops Manager FAQ and the Support briefing. The designer owns the in-app prompt, the release notes and the 60-second demo video. Engineer 1 owns the checklist build. Engineer 2 owns pilot tracking and the accuracy baseline. No extra budget is needed, since every channel is owned or earned. Asset gap: we have no marketing person, so the designer makes the demo video, and the customer story needs the pilot account's approval before it's shared.
- **Timeline:** Phase 1, beta (weeks 1 to 4): weeks 1 and 2, build plus the week-0 accuracy baseline, and Support and the pilot accounts' managers are briefed; weeks 3 and 4, the pilot runs at the 3 accounts with the in-app prompt live, and a weekly accuracy check is the only early stop. Phase 2, launch moment (week 5): read the results at day 28 against the shipping criteria; if it ships, the release goes to all accounts with release notes and account manager outreach. Phase 3, post-launch (weeks 6 to 8): track completion and accuracy weekly, gather pilot coordinator stories for the champions channel, and decide whether to iterate.

## Success Metrics
- **Metrics:** In-tool compliance completion rate: from 48% to at least 58% of coordinator shifts. Median compliance logging time: from 14.6 to 6 minutes or less. Repeat use: the share of coordinators who use the new checklist on at least 4 of 5 shifts from week 2 onwards.
- **Bad signal to watch for:** Completion and speed go up, but variant coordinators report far fewer failed checks than control = blind confirming, not real checks.
- **Likely post-launch decision:** Iterate: completion rises but less than +10 points because coordinators still wait on drivers for results. That would point to drivers reporting checks themselves.


## Pressure Test

**Verdict:** The strategy holds: goal, audience and tier fit together, with no default to "awareness." Two things must be fixed before sign-off: the timeline reads results before the pilot has run 28 days, and one launch activity would contaminate the A/B test.

### 1. Does the audience follow from the goal?
Yes. Engagement for existing coordinators is the right match, and the Ops Manager secondary audience is well reasoned.
- **Correction:** don't target accounts at risk at renewal until the feature has passed the experiment. An unproven change in front of the most fragile customers could speed up the churn it's meant to prevent. Make it phase 2, after the ship decision.

### 2. Is the launch tier honest?
M is right for the pilot. The phase 2 rollout to all accounts is still M-sized (release notes and account manager outreach), which is fine. State that the tier stays at M for the rollout because this is a workflow improvement, not a new product.

### 3. Does each channel reach this audience where they are?
- **Channel 1, in-app prompt: strong.** It reaches coordinators at the exact moment of misery.
- **Channel 2, account manager briefings: right audience, but it breaks the experiment.** Briefing Ops Managers at pilot accounts may lead them to push all coordinators, including the control group. Fix: a neutral briefing during the pilot, and the full explainer only after the read date.
- **Channel 3, pilot champions: weak.** Coordinators at different companies don't talk to each other, and CS calls are with managers, not coordinators. It also depends on unproven results ("compliance done in 5 minutes"). Swap it for a channel we control, with numbers shared only after the read-out.

### 4. Does every activity have an owner, and is every gap surfaced?
Nearly. Three gaps:
- **Owner wording:** "PO/PM own the plan… as PM" is garbled. Use a named owner: Aakash (PM).
- **No owner for compliance sign-off:** pre-filled answers in a compliance record may need approval from Legal or each customer's compliance lead before the pilot. This is the biggest launch risk.
- **Timeline contradiction:** the pilot goes live in week 3 but results are read "at day 28" in week 5, which is about 14 days of data, not 28.

### 5. Do the metrics match the goal, and is the bad signal actionable?
The metrics match Engagement: completion, time and repeat use are adoption measures. Two gaps:
- **No launch metric:** all three are product metrics. Add one that shows the communication worked.
- **The bad signal has no threshold or action:** "far fewer failed checks" needs a number, an owner and a response.

### Rewrites

**Ownership & budget (first sentence):** Aakash (PM) owns the plan, the experiment read-out and the go/no-go decision. The CS lead also owns getting compliance sign-off on pre-filled answers from Legal and each pilot account's compliance lead before go-live.

**Timeline:** Phase 1, beta (weeks 1 to 6): weeks 1 and 2, build, compliance sign-off, the week-0 accuracy baseline, and a neutral briefing for Support and pilot managers; weeks 3 to 6, the pilot runs for 28 days, with a weekly accuracy check as the only early stop. Phase 2, launch moment (week 7): read results against the shipping criteria; if it ships, release to all accounts with release notes, the full manager explainer and account manager outreach, with at-risk accounts first. Phase 3, post-launch (weeks 8 to 10): track completion and accuracy weekly, collect coordinator stories, and decide whether to iterate.

**Channel 2 (addition):** During the pilot, managers get a neutral briefing only, so the control group isn't influenced. The full explainer comes after the read date.

**Channel 3 (Owned):** Release notes and an account admin email, sent only after the ship decision, with real pilot results: the completion rate and median time from the read-out, not estimates.

**Success metrics (addition):** Launch reach: at least 80% of pilot variant coordinators see the in-app prompt and open the new checklist in week 1.

**Bad signal:** If the variant's reported failed-check rate is less than half of control's in any week, the CS lead reviews 20 variant records within 48 hours. If more than 2 are wrong, the pilot is paused and reviewing pre-filled answers becomes required.

### Must fix before sign-off
1. **The read date:** keep the full 28 days of live data (read in week 7).
2. **The neutral manager briefing:** otherwise the experiment's result can't be attributed to the feature.
