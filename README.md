# BPO Hub Transition — Command Center (v2)

An executive control tower for a Business Process Outsourcing (BPO) Hub workforce transition.
Ten pages covering four questions: **where are we today, where are we likely to land, what is
driving the gap, and what would change the outcome.** It combines transition tracking, workforce
composition and planning, work management, a certified metric dictionary, and a chat assistant
that answers from the same calculation layer as every chart — so the two cannot disagree.

**This is a prototype on illustrative, invented data.** No figure on any page is real. It exists
to demonstrate the capability set and to make the dependencies and assumptions behind it explicit.

> **v1 vs v2.** v1 (`bpo-hub-tracker/`) covers the transition only — five pages, savings and
> projection. v2 adds workforce mix and planning, work management, the metric dictionary, the
> integration and export layer, and a workforce roster data model. **They deploy as separate
> Vercel projects from separate repositories.** v1 remains the tighter demo if the audience only
> cares about transition savings.

---

## What is on each page

| # | Page | Answers |
|---|---|---|
| 01 | Transition Summary | Are exits and savings on plan, and where should leadership intervene? |
| 02 | Onshore View | What are we still paying for, and what are late exits costing? |
| 03 | Indonesia View | Is the receiving organisation ready to take the work? |
| 04 | Variance Detail | Which functions are driving the gap, in people and dollars? |
| 05 | Savings & Projection | Where do we land, under which method, and what do the levers do? |
| 06 | Workforce Mix | FTE vs non-FTE against 70/30, vendor concentration, contract cliff, location alignment |
| 07 | Workforce Planning | Historical and forecast workforce, and whether requirement, funding and assignment line up |
| 08 | Work Management | Initiatives, dependencies, trigger points, action items, AI-assisted note analysis |
| 09 | Metric Dictionary | One certified definition per metric, with the switches that change the answer |
| 10 | Integration & Export | Target ecosystem, plus live exports to 2027 CT / EBC, Jira and CSV |

## The point of the Metric Dictionary page

Project managers reported being unable to explain how several headline metrics are derived. Page
09 makes every definition explicit and **puts the contested ones on switches.**

The clearest example: **does the BPO Hub count as non-FTE in the 70/30 ratio?** With it counted,
the workforce reads 60.9% FTE and is 31 people short of target. With it excluded, 66.8% and 10
short — and the forecast reverses direction entirely, because every role transferred to the hub
moves the ratio the wrong way under the first definition.

Nothing about the people changes. Flip the switch on page 09 and watch all ten pages recalculate.
That tension between the transition and the 70/30 commitment is real and needs an owner.

## Opening the tool

**There is no sign-in.** The tool opens straight into the dashboard. A **Viewer / Admin** switch
in the top bar demonstrates role-based access — Admin controls are absent from the page entirely
for a Viewer, not merely disabled. In production, SSO supplies both identity and role.

## Deploying to Vercel

1. Push this folder to its own **private** GitHub repository (separate from v1).
2. **vercel.com/new** → import → framework preset **Other**.
3. Leave *Build Command*, *Output Directory* and *Install Command* **empty**. There is no build step.
4. Deploy. Every push to `main` redeploys.

> ### ⚠️ Private repo and Deployment Protection required
> This build has **no authentication at all**. Anyone with the URL sees everything, including the
> Admin actions and exports. Keep the repository private, turn on **Deployment Protection**, and
> do not put real programme data on an unprotected deployment.

## Data model

| Object | Contents |
|---|---|
| `DATA.roles` | 200 transition roles — the conversion population |
| `DATA.periods`, `DATA.leakage` | Quarterly savings and monthly leakage |
| `DATA.workforce` | 340 positions — FTE, Contractor, Vendor, BPO Hub, with team, capability, funding, contract dates |
| `DATA.wft` | Monthly workforce totals: 12 historical months plus 10 forecast |
| `DATA.initiatives` | 14 initiatives with dependencies, required vs assigned headcount, trigger points |
| `DATA.actions` | 28 action items with owners, due dates and free-text notes |
| `DATA.funding` | Required vs funded vs assigned positions, by domain |
| `DATA.policy` | Targets and the definition switches surfaced on page 09 |

Transition data lives in `js/data.js`; workforce, planning and execution data in `js/workforce.js`.

## Filtering

Slicers are grouped into **Transition & shared** and **Workforce**. `domain`, `location` and
`businessUnit` are shared — selecting one filters *both* the transition roles and the workforce
roster, so a single click moves the whole application. Worker type, team, capability, funding
source and vendor filter the roster only. Every chart element is clickable.

## Exports (page 10, live)

- **2027 CT / EBC workbook** — four sheets: summary, position lines, monthly forecast curve, funding by domain.
- **Jira import CSV** — action items in Jira's import shape: summary, type, priority, assignee, due date, epic link.
- **Workforce roster CSV** — the filtered roster.

All generated in the browser from the current filtered view. Nothing is transmitted.

## Weekly Excel refresh

Unchanged from v1: **Admin → Actions → Download blank template**, send it to the BPO Hub team,
drag the returned file onto **Upload data**. Validation blocks on structural errors, warns on row
count changes, and previews metric deltas before anything commits. Parsed entirely in the browser.

> The Fabric migration replaces this manual step. See the Bronze/Silver notebooks supplied
> separately — the file lands in OneLake on a schedule and the manual upload retires.

## AI-assisted note analysis

Free-text status notes on action items are scanned against a maintained keyword set grouped into
themes (dependency, timeline, resourcing, data quality, governance, optimism risk), weighted by
status, priority and how overdue an item is. **Deterministic and explainable — it cannot invent a
risk that is not in the text.** In production this becomes a language model behind the same
interface, with the metrics layer still the only source of figures.

## Architecture rule

`js/metrics.js` is the **only** place any aggregation is computed. KPI cards, charts, storylines,
forecasts, exports, email drafts and the chat assistant all call the same pure functions of
`(DATA, activeFilters)`. That is what guarantees the assistant can never contradict a chart, and
it is the same principle a certified semantic model enforces at platform scale.

## What is demo-grade (honest list)

- **Authentication** — none. Private repo plus Deployment Protection are the only controls.
- **All data** — invented. Transition aggregates reconcile to the approved wireframe; workforce data is synthetic.
- **Leakage, savings-at-risk, and the scenario coefficients** — directional, pending ratification.
- **Forecast methods, anomaly thresholds and scenario levers** — chosen by the builder, not derived from programme history. These need validating with programme leadership.
- **Storyline and chat assistant** — rule-based, not a language model, by design.
- **Persistence** — browser localStorage only.
- **Integrations** — the exports are real; the inbound connections on page 10 marked "planned" are not built.

## Project layout

```
index.html                the command center (10 pages)
data-flow-diagram.html    standalone leadership one-pager (/data-flow-diagram)
css/styles.css            Aberdeen brand system — palette is locked
js/data.js                transition data model
js/workforce.js           workforce, WFT forecast, initiatives, actions, funding, policy
js/metrics.js             the ONLY aggregation layer
js/forecast.js            projections, confidence band, leakage forecast, anomalies
js/app.js                 shell, filtering, transition pages, scenarios, role switch
js/app-workforce.js       pages 06-10 rendering
js/exports.js             EBC / Jira / roster exports
js/admin.js               admin actions, email drafts, action log
js/chatbot.js             intent parser over the metrics layer
js/upload.js              Excel template, validation, preview, commit
```
