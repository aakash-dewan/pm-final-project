# RouteLogic: Strategic Discovery Map

> **Takeaway:** Trust in the core loop decides renewal, not features.

This map traces one business outcome to four opportunity areas. For each area it lists the riskiest assumptions to test first and one discovery question, with the method for answering it. It is synthesized from 12 user research notes (UXR-01 to UXR-12) and 10 bug reports (BUG-2031 to BUG-2090). It contains no solutions or roadmap on purpose.

---

## Map

```mermaid
flowchart TD
    O["<b>Outcome: protect enterprise renewal</b><br/>by making the daily driver loop something users trust over their workarounds"]

    O --> A["<b>Drivers can trust the app to hold their route</b><br/>Evidence: strong"]
    O --> B["<b>Driver and dispatch see the same truth, live</b><br/>Evidence: strong"]
    O --> C["<b>Core actions take seconds, not screens</b><br/>Evidence: strong"]
    O --> D["<b>Routes reflect the ground drivers know</b><br/>Evidence: thin"]

    A --> A1["Assumption: paper manifests signal failure, not habit"]
    A --> A2["Assumption: offline failure is a rural problem only"]
    A1 --> AQ["Q: What would make a driver leave the paper at home?"]
    A2 --> AQ

    B --> B1["Assumption: WhatsApp is a workaround for lag, not a preference"]
    B --> B2["Assumption: lag breaks trust more than missing context"]
    B1 --> BQ["Q: What does WhatsApp give dispatchers that the board doesn't?"]
    B2 --> BQ

    C --> C1["Assumption: the core 5% is the same across fleets"]
    C --> C2["Assumption: bloat comes from admin requests, not driver needs"]
    C1 --> CQ["Q: Which 5% do frontline users actually use, and in what order?"]
    C2 --> CQ

    D --> D1["Assumption: overrides hold local knowledge worth capturing"]
    D --> D2["Assumption: high override rates hold across fleets"]
    D1 --> DQ["Q: How often, and why, do drivers override the route?"]
    D2 --> DQ

    classDef outcome fill:#F9D9C4,stroke:#C0703F,color:#000
    classDef opp fill:#D6E6F7,stroke:#4A7BB7,color:#000
    classDef assume fill:#FFF3B8,stroke:#C9A700,color:#000
    classDef question fill:#FFFFFF,stroke:#888888,color:#000
    class O outcome
    class A,B,C,D opp
    class A1,A2,B1,B2,C1,C2,D1,D2 assume
    class AQ,BQ,CQ,DQ question
```

---

## Outcome

**Protect enterprise renewal** by making the daily driver loop something users trust more than their workarounds (WhatsApp groups, paper manifests, screenshots, texting dispatch).

## Opportunity areas

### 1. Drivers can trust the app to hold their route

- **Evidence:** strong · BUG-2031, BUG-2050, BUG-2061 · UXR-03, UXR-06, UXR-07, UXR-12
- **Riskiest assumptions**
  - Paper manifests signal failure, not habit: fix reliability and they disappear.
  - Offline failure is a rural problem only, not a wider signal-gap issue in cities.
- **Discovery question:** What would make a driver leave the paper at home?
- **Method:** Diary study + crash and offline telemetry by route type.

### 2. Driver and dispatch see the same truth, live

- **Evidence:** strong · BUG-2044, BUG-2072 · UXR-02, UXR-09
- **Riskiest assumptions**
  - WhatsApp is a workaround for lag, not a channel dispatchers would keep anyway.
  - Lag breaks trust more than missing context in the updates themselves.
- **Discovery question:** What does WhatsApp give dispatchers that the board doesn't?
- **Method:** Shadow-channel audit with 3 to 5 dispatch teams.

### 3. Core actions take seconds, not screens

- **Evidence:** strong · BUG-2055, BUG-2079 · UXR-01, UXR-04, UXR-08, UXR-11, UXR-12 (focus group)
- **Riskiest assumptions**
  - The "core 5%" is the same across fleets, so one lean home screen fits all.
  - Feature bloat is driven by enterprise admin requests, not driver needs.
- **Discovery question:** Which 5% do frontline users actually use, and in what order?
- **Method:** Usage analytics + doorstep contextual inquiry.

### 4. Routes reflect the ground drivers know

- **Evidence:** thin · BUG-2068 · UXR-05
- **Riskiest assumptions**
  - Driver overrides hold local knowledge worth capturing, not just personal habit.
  - High override rates hold across fleets, not one driver's frustration.
- **Discovery question:** How often, and why, do drivers override the route?
- **Method:** Override logging + ride-alongs on urban and rural routes.

---

## Evidence gaps across the map

| Gap | Why it matters |
| --- | --- |
| Renewal risk rests on 2 voices (UXR-04, UXR-10) | The commercial case is credible but unquantified; churn drivers are unknown. |
| Half the sources are drivers | Admins and economic buyers, who sign renewals, are underrepresented. |
| Bug severity may not track user impact | BUG-2068 and BUG-2079 (Medium) and BUG-2090 (Low) describe daily, universal friction. |

## Open question

**Which outcome should anchor this map?**
Working assumption: *enterprise renewal* (over driver adoption). Anchoring on driver adoption instead would pull onboarding and feature bloat higher.

---

## Source index

| ID | Summary | Severity |
| --- | --- | --- |
| BUG-2031 | Crash on Android 12/13 with 40+ stops; remaining route lost | Critical |
| BUG-2044 | Reassignments take 8 to 15 min to reach drivers; no push | Critical |
| BUG-2050 | Offline mode doesn't cache stop list | High |
| BUG-2055 | Mark delivered needs 3 taps across 3 screens | High |
| BUG-2061 | POD photo upload fails silently on weak signal (~35%) | High |
| BUG-2068 | Optimization ignores closures and access constraints | Medium |
| BUG-2072 | Driver status lags 20 to 60 min on dispatch dashboard | Medium |
| BUG-2079 | Core actions buried 2 to 3 levels deep | Medium |
| BUG-2085 | GPS drift up to 200m in dense urban areas | Low |
| BUG-2090 | Onboarding tutorial can't be reopened | Low |
