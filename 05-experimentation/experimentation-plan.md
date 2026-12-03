# A/B Experiment Brief, RouteLogic (B2B)

## Parameters
| Parameter | Decision |
|---|---|
| Feature under test | One-Click Compliance Checklist: all checks on one screen grouped by vehicle, last shift's passes pre-filled, one tap to submit |
| Persona | The Fleet Coordinator: assigns routes, logs compliance checks and hands off shifts |
| Expected outcome | More coordinators complete compliance checks inside RouteLogic, in less time |
| Primary success metric | In-tool compliance completion rate (coordinator shifts with a submitted checklist) |
| Baseline rate | 48% of coordinator shifts complete compliance in RouteLogic |
| Guardrail metric | Compliance record accuracy (records passing review without corrections) |
| Guardrail boundary | Must not drop more than 2 pts below control |
| Second guardrail | · |
| Minimum Detectable Effect | +10 pts |
| Sample size per arm | 390 |
| Traffic split | 50 / 50, split by coordinator within each account |
| Test duration | 28 days (4 weekly cycles) |
| Significance threshold | p < 0.05 (95%) |

## Control vs. Variant
- **Control (A):** Today's step-by-step compliance flow, filled in from scratch every shift. It takes 14.6 minutes against a 3-minute benchmark, and only 48% of coordinators complete it in the tool.
- **Variant (B):** The One-Click Compliance Checklist: all checks on one screen, grouped by vehicle, with last shift's passes pre-filled and one tap to submit. Failed checks are never pre-filled, and pre-filled answers stay flagged until reviewed.
- **Held constant (isolation check):** The app version, compliance questions and rules, accounts and vehicles, dispatch board, route optimizer, driver app, notifications and tracking are all the same in both arms. Neither group gets extra training.

## Hypothesis
> I believe that One-Click Compliance Checklist: all checks on one screen grouped by vehicle, last shift's passes pre-filled, one tap to submit for The Fleet Coordinator: assigns routes, logs compliance checks and hands off shifts will result in More coordinators complete compliance checks inside RouteLogic, in less time, as measured by a +10 pts change in In-tool compliance completion rate (coordinator shifts with a submitted checklist) within 28 days (4 weekly cycles). We will protect Compliance record accuracy (records passing review without corrections) throughout the test.

## Shipping criteria
> We will **ship** if In-tool compliance completion rate (coordinator shifts with a submitted checklist) improves by ≥ +10 pts at p < 0.05 (95%) and Compliance record accuracy (records passing review without corrections) does not reach Must not drop more than 2 pts below control after 28 days (4 weekly cycles).
> We will **iterate** if direction is positive but lift is below the MDE.
> We will **kill** if the primary metric shows no improvement or moves negatively.
> The read date is fixed at the end of 28 days (4 weekly cycles), no results reviewed before this date.
