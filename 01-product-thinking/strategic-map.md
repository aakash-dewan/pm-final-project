# Strategic Discovery Map: RouteLogic Velocity

> **Module 1 · Exercise 1.** Repo file `strategic-map.md`. Built from [`problem-hook.md`](problem-hook.md), grounded in the RouteLogic research notes (UXR-01 to UXR-12) and bug reports (BUG-2031 to BUG-2090).

> **Takeaway:** Velocity's urgency is real; its persona and its 30% are still unproven.

The map runs from one business outcome, through the opportunities the problem hook claims, to the riskiest assumptions behind each and the discovery work that would prove or kill them. It holds no solutions or roadmap on purpose: Velocity is the bet being tested, not a given.

---

## Map

```mermaid
flowchart TD
    O["<b>Outcome</b><br/>Protect enterprise renewals (est. 30% at risk) by making RouteLogic the system coordinators work in, not around"]

    O --> P1["<b>1. Daily disruptions handled in seconds</b><br/>Evidence: medium"]
    O --> P2["<b>2. Work happens inside RouteLogic</b><br/>Evidence: strong"]
    O --> P3["<b>3. Frontline sentiment seen before renewal</b><br/>Evidence: thin"]
    O --> P4["<b>4. Complexity stops growing each release</b><br/>Evidence: medium"]

    P1 --> A1a["Re-routing is slow because of screens, not data lag"]
    P1 --> A1b["Coordinators share the same handful of daily tasks"]
    A1a --> Q1["Q: Where do the minutes go in a 7 AM re-route?"]
    A1b --> Q1

    P2 --> A2a["Spreadsheets and WhatsApp are workarounds, not preferences"]
    P2 --> A2b["Faster workflows bring the work back in-product"]
    A2a --> Q2["Q: What do the workarounds give that RouteLogic doesn't?"]
    A2b --> Q2

    P3 --> A3a["Usability, not price, drives the renewal risk"]
    P3 --> A3b["Rivals are already inside our accounts"]
    A3a --> Q3["Q: Why do at-risk accounts say they're at risk?"]
    A3b --> Q3

    P4 --> A4a["A fast lane can coexist with the full suite"]
    P4 --> A4b["Admins will accept less in the frontline view"]
    A4a --> Q4["Q: Can one product serve buyer and frontline without splitting?"]
    A4b --> Q4

    X["<b>Core tension</b><br/>Coordinator in the hook, or driver in the research?"]
    X -.-> P1
    X -.-> P2

    classDef outcome fill:#F9D9C4,stroke:#C0703F,color:#000
    classDef opp fill:#D6E6F7,stroke:#4A7BB7,color:#000
    classDef assume fill:#FFF3B8,stroke:#C9A700,color:#000
    classDef question fill:#FFFFFF,stroke:#888888,color:#000
    classDef tension fill:#F8D4DE,stroke:#B5476B,color:#000
    class O outcome
    class P1,P2,P3,P4 opp
    class A1a,A1b,A2a,A2b,A3a,A3b,A4a,A4b assume
    class Q1,Q2,Q3,Q4 question
    class X tension
```

---

## Outcome

**Protect enterprise renewals** (an estimated 30% at risk) by making RouteLogic the system frontline teams work *in*, not the one they feed after working *around* it.

## Core tension ⚠️

**Who is Velocity for?** The problem hook follows a dispatch coordinator; most of the research speaks for drivers (UXR-01, 03, 05, 06, 11, 12). Opportunities 1 and 2 change shape depending on the answer, so settle this before any other discovery.

---

## Opportunities

### 1. Coordinators handle daily disruptions in seconds, not screens

- **Source in hook:** moment of misery (7 AM re-route takes several screens).
- **Evidence:** medium · UXR-02, UXR-08 · BUG-2044, BUG-2079 · the hook's own scenario is stated as belief, not observed.
- **Riskiest assumptions**
  - Re-routing is slow because of screen count, not because of data lag (BUG-2044: 8 to 15 min propagation).
  - Coordinators across accounts share the same handful of daily tasks.
- **Discovery question:** Where do the minutes actually go in a 7 AM re-route?
- **Method:** Contextual inquiry at 3 to 5 dispatch desks during morning peak + task timing from product analytics.

### 2. Work happens inside RouteLogic, not around it

- **Source in hook:** "a system of record they feed, not a system that helps them work."
- **Evidence:** strong · UXR-02, UXR-09, UXR-12 · BUG-2044, BUG-2072.
- **Riskiest assumptions**
  - Spreadsheets and WhatsApp are workarounds for product failures, not channels teams prefer anyway.
  - Faster core workflows are enough to bring the work back in-product.
- **Discovery question:** What do the workarounds give teams that RouteLogic doesn't?
- **Method:** Shadow-channel audit (what flows through WhatsApp and spreadsheets, and why) + spreadsheet export rates by account.

### 3. Frontline sentiment is visible before renewal

- **Source in hook:** "renewals are decided by frontline sentiment, and rivals may already be inside our accounts."
- **Evidence:** thin · UXR-04, UXR-10 only · the 30% figure is an estimate.
- **Riskiest assumptions**
  - Usability, not price or contract terms, drives the renewal risk.
  - Rivals are already being trialled inside our accounts.
- **Discovery question:** Why do at-risk accounts say they're at risk?
- **Method:** Renewal-risk review with account managers + churn and downgrade interviews with economic buyers.

### 4. Complexity stops growing with every release

- **Source in hook:** "each new feature added to defend accounts deepens the complexity driving them away."
- **Evidence:** medium · UXR-04, UXR-11 · BUG-2079.
- **Riskiest assumptions**
  - A fast lane can coexist with the full suite without becoming one more layer.
  - Admins and buyers will accept less in the frontline view.
- **Discovery question:** Can one product serve the buyer and the frontline without splitting in two?
- **Method:** Feature usage analysis by role + buyer interviews on what they would trade away.

---

## Assumption priority

Ranked by how much the hook depends on each assumption and how little evidence supports it today. Test from the top.

| # | Assumption | Importance | Evidence today | Test first? |
|---|---|---|---|---|
| 1 | Coordinators, not drivers, are the users who decide renewal | High | Weak | Yes |
| 2 | Usability, not price, drives the renewal risk | High | Weak | Yes |
| 3 | Re-routing is slow because of screens, not data lag | High | Mixed | Yes |
| 4 | Workarounds are product failures, not preferences | High | Medium | Next |
| 5 | Coordinators share the same daily tasks | Medium | Weak | Next |
| 6 | A fast lane can coexist with the full suite | Medium | Weak | Later |
| 7 | Rivals are already inside our accounts | Medium | Weak | Later |
| 8 | Admins will accept less in the frontline view | Medium | None | Later |

---

## Evidence gaps

| Gap | Why it matters |
|---|---|
| The 30% renewal-risk figure is an estimate | The hook's urgency rests on it; needs account-level renewal data |
| The moment of misery is stated as belief | Needs observation or a direct quote (UXR-02 is the closest) |
| Coordinators are thinly represented in research | The hook's persona has the least direct evidence |
| Renewal risk rests on 2 voices (UXR-04, UXR-10) | Buyers who sign renewals are underrepresented |
