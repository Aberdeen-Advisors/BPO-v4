# CLAUDE.md — BPO Hub Transition Command Center (v2)

## What this is

A static, executive-grade demo (plain HTML/CSS/JS, CDN deps, no build step) covering a BPO Hub
workforce transition **and** the surrounding workforce, planning and execution picture. Ten pages.
Deploys to Vercel as-is and opens from `file://`. All data is invented.

**v2 is a separate deployment from v1** (`bpo-hub-tracker/`). Do not merge them.

## The one architectural rule

**`js/metrics.js` is the ONLY place aggregations are computed.** Every consumer — KPI cards,
charts, storylines, forecasts, exports, email drafts, the chat assistant — calls the same pure
functions of `(DATA, activeFilters)`. Never compute a figure elsewhere and never hardcode one in
markup. This is what stops the assistant contradicting a chart, and it is the principle a
certified semantic model enforces later.

Presentation code may live in several files (`app.js`, `app-workforce.js`, `exports.js`). That is
fine. Aggregation may not.

## File responsibilities

| File | Owns |
|---|---|
| `js/data.js` | Transition `DATA` (roles, periods, functions, leakage, prior snapshot) |
| `js/workforce.js` | `DATA.workforce`, `.wft`, `.initiatives`, `.actions`, `.funding`, `.policy` |
| `js/metrics.js` | All aggregation, both entities. `FILTER_DIMS` (roles), `WORKFORCE_DIMS` (roster), `ALL_DIMS` (chips) |
| `js/forecast.js` | Forecast methods, confidence band, leakage projection, anomalies |
| `js/app.js` | Shell, routing, role switch, filtering, pages 01–05, scenario workbench |
| `js/app-workforce.js` | Pages 06–10 rendering, policy switches, note analysis, scenario drill-down |
| `js/exports.js` | 2027 CT / EBC workbook, Jira CSV, roster CSV |
| `js/admin.js` | Admin-only DOM — mounted only when role === Admin |
| `js/chatbot.js` | Intent parser → METRICS. Transition **and** workforce intents |
| `js/upload.js` | SheetJS template, validation, delta preview, localStorage commit |

Script tags load in dependency order in `index.html` — no ES modules (must work from `file://`).

## Filter dimensions

- `domain`, `location`, `businessUnit` are **shared** — they filter transition roles *and* the
  workforce roster. One selection moves the whole application.
- `wave`, `functionName`, `status`, `ktStatus`, `ktStage`, `statusBucket`, `varianceBucket` —
  transition roles only.
- `workerType`, `team`, `capability`, `fundingSource`, `vendorName` — workforce roster only.

Never add a workforce dimension to `FILTER_DIMS`; `filterRoles` would then exclude every role.

## Policy switches

`DATA.policy` holds the contested definitions, surfaced on page 09. Changing one must recalculate
every page — always route changes through `APP.updateAll()`. The important one is
`bpoHubCountsAsNonFte`: it reverses whether the workforce is on or off the 70/30 target, and
reverses the direction of the forecast. Keep both readings visible; never present one silently.

## Brand constraints (locked)

- Palette: Aberdeen Blue `#09375F`, Verdigris `#44B0B1`, White, Onyx `#404040`; charts/status only:
  Sky `#5CC8FF`, Jade `#00A676`, Gold `#F7D002`, Jasper `#DB504A`. No other hex values.
- Poppins throughout (200 headings / 500 labels / 400 body), Arial fallback. No monospace.
- **Never Verdigris text on white.** RAG on white uses Jade / `#8A7400` / Jasper, always paired
  with a text label — never colour alone.
- Chart series order: Blue → Verdigris → Sky → Gold → Jade → Jasper.
- Logos are the real SVGs in `assets/` — never draw or synthesize one.

## Data invariants

**Transition:** 200 roles · 117 exited · 70 stabilized · 19 overdue · $2.8M realized vs $3.4M
plan-to-date · $6.0M target · $4,707K function-allocated (reconciliation gap $1,293K) · $496K
across the four zero-realization functions.

**Workforce:** 340 positions — 207 FTE / 48 Contractor / 55 Vendor / 30 BPO Hub · 60.9% FTE
including the hub, 66.8% excluding · 7 vendors, 4 fragmented teams · 23 contracts inside the
90-day cliff · 3 single-point-of-failure capabilities · 14 initiatives, 4 dependency-blocked ·
28 action items, 5 overdue.

## Anonymization

Always "BPO Hub" for the delivery organisation, "Indonesia" for the offshore location, "Onshore"
for the source footprint. The pre-anonymization programme terms and the former offshore country
name must never appear in any file, comment or variable name. **No personal names anywhere** —
owners are roles ("Transition Lead", "Domain Lead — Data"), vendors are Greek letters, positions
are `W-001`. Emails use `*@client.example`.

## Verify before committing

`node --check js/*.js`, load the page, walk all ten tabs, confirm zero console errors, check no
page renders `undefined` or `NaN`, spot-check chatbot answers against the visuals, confirm the
Viewer role contains no admin DOM, and confirm flipping `bpoHubCountsAsNonFte` moves every
affected page. There is no login screen — do not reintroduce one.
