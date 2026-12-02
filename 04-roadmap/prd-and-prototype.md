# One-Click Compliance Checklist, Simplified PRD (RouteLogic)

**Author:** Me · **Status:** Draft · **Target:** High-Fidelity Prototype · **Persona:** The Fleet Coordinator: assigns routes, logs compliance checks and hands off shifts.

## 1. The Big Picture
- **Vision:** To eliminate the 14.6-minute compliance step by putting every check on one pre-filled screen that coordinators submit with one tap.
- **Press release:** Today, RouteLogic launched the One-Click Compliance Checklist for fleet coordinators. Logging compliance used to take 14.6 minutes against a 3-minute benchmark, and only 48% of coordinators completed it in the tool. The rest finished their shift on WhatsApp and spreadsheets. 
Now every check for the shift sits on one screen, pre-filled with last shift's answers. Coordinators change only what's different and submit everything with one tap. Pre-filled answers stay flagged until they're reviewed, and failed checks are never carried over, so faster logging never means weaker records.
- **Success metric:** In-tool compliance completion rate, from 48% to 70% (pilot target: clear upward trend)
- **Guardrail:** Compliance record accuracy stays at or above baseline

## 2. The Details
### User stories
- As a fleet coordinator, I want all of this shift's compliance checks on one screen with last shift's answers pre-filled, so that I only spend time on what has changed.
- As a fleet coordinator, I want to submit the whole checklist with one tap, so that I can get back to dispatch without confirming items one by one.
- As an ops manager, I want to see which answers were carried over and which were changed, so that I can trust the compliance record a faster flow produces.
### Screens to build
- 1. Home, dispatch view with a "Compliance checks due" card showing 4 vehicles, the due time, a "Not started" status and a "Start checks" button.
- 2. Core, single-screen checklist grouped by vehicle (4 vehicles, 5 checks each). Each check has a Pass / Fail / N/A toggle and a tag ("From last shift", "Updated", "Reviewed" or "Needs a fresh check"). A summary bar shows the counts, and a sticky "Submit all checks" button shows how many checks are still unanswered.
- 3. Confirmation, "Compliance checks submitted" with the time taken, who submitted and when, and counts of carried-over, updated and failed answers, plus a "Back to dispatch" button.
### Functional requirements
- The system must show all checks for the shift on one screen, with no step-by-step navigation.
- The system must pre-fill a check with Pass only if it passed last shift.
- The system must leave a check blank if it failed last shift or has no history.
- The system must tag every pre-filled answer "From last shift" until the coordinator interacts with it.
- The system must let the coordinator change any answer with one tap.
- The system must block submission until all 20 checks have an answer, showing the number still unanswered on the Submit button.
- The system must require a note for any check answered Fail.
- The system must record who submitted, when, and the counts of carried-over, updated and failed answers.
### Smart behaviors (Situation → Outcome)
- If a check passed last shift → pre-fill Pass and tag it "From last shift"
- If a check failed last shift → leave it blank and tag it "Needs a fresh check"
- If a vehicle has no history → leave all its checks blank and required
- If the coordinator changes a pre-filled answer → tag it "Updated" and refresh the summary bar
- If the coordinator taps a pre-filled answer without changing it → tag it "Reviewed"
- If a check is answered Fail → show a note field and block submit until it has text
- If the coordinator taps Submit with checks still blank → scroll to the first blank check and highlight it
- If the checklist is submitted in under 30 seconds with 90% or more of pre-filled answers unchanged → show "13 of 13 pre-filled answers unchanged from last shift. Submit?"
### Technical constraints
- No external API calls; React useState only; no backend or database; no login, with the coordinator name hard-coded; all mock data inline (4 vehicles × 5 checks, including 2 failed checks and 1 new vehicle); no localStorage; no routing library; no AI calls; screens switch on a single state value.

## 3. The Logistics
### Features out
- No AI-predicted answers / telematics pre-fill / compliance rule changes / per-check audit stamp / audit PDF export / handoff or daily report changes / mobile rebuild / driver-side changes / offline mode / save and resume / login
### Edge cases & safety guard
- New vehicle with no history → all checks blank and required; Failed check last shift → never pre-filled; Submit with blanks → scroll to the first blank and highlight it; Fail with no note → submit blocked; All answers unchanged and submitted fast → confirm before saving; Refresh mid-checklist → progress lost (save and resume deferred to V2); Safety: never invent, guess or suggest an answer, and never carry a failed check forward.
### Decision log
- Removed smart and AI pre-fill to focus on last-shift answers, so the build fits about 2 weeks and the product never guesses on compliance data. Removed new pilot tracking to focus build time on the checklist, using existing workflow analytics to measure the pilot.
### Evals
- Time on task: median from "Start checks" to submit is 6 minutes or less (down from 14.6), tested with 5 coordinators; Accuracy: 90% or more of testers catch all 3 seeded changes out of 20 checks; Safety: 100% of previously failed checks appear blank, and the quick-submit confirmation fires on every submit under 30 seconds with 90% or more of pre-filled answers unchanged.
- Testers receive a short shift brief listing 3 real-world changes (for example, "Van 2's tyres are now worn") before starting.

## MoSCoW scope
- **Must:** Single-screen checklist reusing existing fields; Pre-fill answers from last shift; One-tap submit for the whole checklist; Visual flag on unchanged pre-filled answers; Block submit until every check is answered, and require a note for any Fail; Show who submitted and when on the confirmation
- **Should:** Pilot tracking, only if existing analytics can't isolate the new flow; Changed items shown first
- **Could:** Smart pre-fill from telematics or driver data; Bulk confirm across vehicles; Progress indicator inside the checklist; Tablet and phone layout
- **Won't (now):** AI-predicted answers; Changes to compliance rules or checklist questions; Per-check audit stamp; Audit PDF export (B9); Shift handoff and daily report changes (B3, B2); Mobile dashboard rebuild (B4); Driver-side checklist changes; Offline mode; Save and resume an interrupted checklist

---
**Builder hook:** Build a working prototype based on this PRD. Use the User Story as the core flow, Functional Requirements as build constraints, and prioritize speed and clarity over visual complexity.
