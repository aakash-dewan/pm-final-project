# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md`, part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md**; it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## High-level product roadmap

_Future direction, key milestones, and phased execution over time._

**Initiative:** RouteLogic Velocity · **Team:** 2 engineers, 1 designer, 1 CS lead
**Persona:** The Fleet Coordinator, who assigns routes, logs compliance checks and hands off shifts
**Primary metric:** In-tool compliance completion rate, from 48% to 70%
**Guardrail:** Compliance record accuracy must not fall below its pre-pilot baseline

### Now · Pilot (4 weeks, 3 accounts)
- **B1 One-Click Compliance Checklist:** Directly fixes the 14.6-minute compliance step; the only feature that moves my primary metric.
- **B11 Pre-fill markers + audit stamp:** Ships with B1 so faster compliance doesn't hurt record accuracy.

**Milestone:** Pilot read-out against the shipping criteria (+10 points completion, accuracy held).

### Next · GA release (weeks 5 to 8)
- **B3 Shift Handoff Wizard:** Handoff is the next drop-off (48% to 31%) once compliance is fixed.
- **B6 Driver Alert Notifications:** Late route changes push dispatch onto WhatsApp; helps drivers, my secondary persona.

**Milestone:** Compliance and handoff completion tracked across all accounts.

### Later · Backlog
- **B2 Smart Daily Report Auto-Fill:** The report comes after the compliance drop-off, so it helps few coordinators until B1 lands.
- **B9 Compliance Audit Trail Export:** Protects my guardrail, but doesn't change completion rates.
- **B5 Step Progress Indicator:** Cheap, but showing progress doesn't make compliance faster.
- **B10 In-App Coordinator Training:** Training can't fix a task that's five times too slow.

### Cut
- **B4 Mobile-First Coordinator Dashboard:** A big rebuild on an untested mobile assumption; won't fit a 4-week pilot.
- **B7 Contextual AI ETA Display:** Only 11% adoption and unrelated to the coordinator's friction.
- **B8 Fleet Analytics Manager View:** A Sales request; managers already rate Reporting 4.5.

### Scoring summary
| Feature | Value | Effort | Quadrant | Decision |
|---|---|---|---|---|
| B1 One-Click Compliance Checklist | 5 | 3 | Major Project | Now |
| B11 Pre-fill markers + audit stamp | 3 | 2 | Fill-In | Now (with B1) |
| B3 Shift Handoff Wizard | 4 | 3 | Major Project | Next |
| B6 Driver Alert Notifications | 3 | 2 | Fill-In | Next |
| B2 Smart Daily Report Auto-Fill | 3 | 4 | Time Sinker | Later |
| B9 Compliance Audit Trail Export | 2 | 2 | Fill-In | Later |
| B5 Step Progress Indicator | 2 | 1 | Fill-In | Later |
| B10 In-App Coordinator Training | 2 | 2 | Fill-In | Later |
| B4 Mobile-First Coordinator Dashboard | 3 | 5 | Time Sinker | Cut |
| B7 Contextual AI ETA Display | 1 | 3 | Time Sinker | Cut |
| B8 Fleet Analytics Manager View | 1 | 4 | Time Sinker | Cut |

No feature scored as a Quick Win, so the roadmap leads with the one high-value bet (B1), scoped down to fit the pilot.

**Interactive roadmap:** https://claude.ai/artifact/94xYWDqH2CRCLUvPWRozoD

## PRD snippets

_The key elements of your simplified PRD._

**Feature:** One-Click Compliance Checklist (B1)

**Vision:** To eliminate the 14.6-minute compliance step by putting every check on one pre-filled screen that coordinators submit with one tap.

**Problem:** Logging compliance checks takes coordinators 14.6 minutes against a 3-minute benchmark. Only 48% complete it in RouteLogic; the rest finish the shift on WhatsApp and spreadsheets.

**Success metrics**
- **Primary:** In-tool compliance completion rate, from 48% to 70% (pilot: clear upward trend).
- **Guardrail:** Compliance record accuracy stays at or above baseline.

**Must-Haves**
1. Single-screen checklist reusing existing fields
2. Pre-fill answers from last shift
3. One-tap submit for the whole checklist
4. Visual flag on unchanged pre-filled answers
5. Block submit until every check is answered, and require a note for any Fail
6. Show who submitted and when on the confirmation

**Key smart behaviours**
- If a check passed last shift → pre-fill Pass and flag it "From last shift"
- If a check failed last shift → leave it blank; a failure is never carried over
- If a vehicle has no history → all its checks start blank and required
- If the checklist is submitted in under 30 seconds with 90% or more of pre-filled answers unchanged → ask the coordinator to confirm before saving

**Won't-Have (now):** AI-predicted answers, telematics pre-fill, changes to compliance rules, per-check audit stamp, audit PDF export, handoff and daily report changes, mobile rebuild, driver-side changes, offline mode.

**Decision log**
- Pre-fill uses last shift's answers, not AI prediction, so the build fits about 2 weeks and the product never guesses on compliance data.
- The pilot uses existing workflow analytics rather than new tracking, so build time goes into the checklist.

Full PRD: see `prd-and-prototype.md`.

## Wireframes / prototype

_A visual or interactive model of your proposed solution._

**Interactive prototype:** https://claude.ai/artifact/5yZVbr375Wy3Dpqed1uKST

A clickable, mobile-ready prototype with three screens:
1. **Home:** the dispatch view with a "Compliance checks due" card (4 vehicles, due time, status).
2. **Checklist:** 20 checks grouped into vehicle tabs, each showing what's left to do. Pre-filled answers are highlighted with a "Confirm ✓" action, failed checks from last shift start blank, and one "Submit all checks" button finishes the shift.
3. **Confirmation:** time taken against the 14.6-minute average, who submitted and when, and counts of carried-over, updated and failed answers.

A test brief on the home screen lists three seeded real-world changes for usability testing, so the accuracy eval can check whether testers catch them.
