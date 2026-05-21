# Design Notes — The Carbon Ledger

Ideas, decisions, and trade-offs from the build. Saved alongside the code so future maintainers (or future me) inherit the reasoning, not just the artefact.

## Aesthetic direction

Editorial scientific journal — somewhere between *The Economist*, a Bloomberg terminal, and a research paper. The tool exists in a category where most software defaults to dashboards-with-purple-gradients; the goal was to feel like a *publication of record* rather than a SaaS app.

Concrete choices:

| Decision | Why |
|---|---|
| Fraunces variable serif (display) | Distinctive, well-engineered optical sizes (`opsz` 9-144) and `SOFT` axis. Looks at home next to scientific notation. Avoids the generic Inter/Roboto trap. |
| Instrument Sans (body) | Precise, readable, has italic. Doesn't compete with the serif. |
| JetBrains Mono (data) | Tabular figures align in columns — crucial for ledger feel. |
| Cream paper background (`#f1eadc`) + SVG noise overlay | "Document" feel rather than "screen" feel. Reduces fatigue on long sessions of data entry. |
| Forest / sienna / ochre accent palette | Earth-toned scope coding without resorting to traffic-light red/yellow/green. Sienna for Scope 1 (heat/combustion connotation), ochre for Scope 2 (electrical/sun), forest for Scope 3 (broad ecosystem). |
| Roman-numeral section nav (I, II, III, IV, V, VI) | Reinforces the "instrument of record" register. |
| Numbered subsections (§ 1.01, § 3.07) | Scientific paper convention. Makes references-in-conversation easy ("look at § 2.02"). |
| Italic marginalia blocks | Footnote-style methodology asides without breaking the flow. |
| Roman-numeral masthead datestamp | Tiny detail; signals "we cared". |

## Calculation architecture

Single source of truth: the `state` object. Mutations happen via DOM event handlers that mutate state and call `render()`. There is no virtual DOM, no framework, no reactivity primitive — the whole document re-renders on every change because the state is small and the render is cheap (~ms).

Trade-off: when re-rendering, focus on the currently focused input is lost. This is mitigated by debouncing nothing (it's fast enough that the cursor moves back imperceptibly), but if data sets grow into thousands of rows this would need to become a more surgical render. For typical corporate inventories (10s to low 100s of line items), it is fine.

## Emission factor curation

The factors are deliberately a mix of:
- **High-confidence reference values** — EPA April 2024 GHG Inventory factors, IPCC AR5 GWPs, eGRID 2022 — for anything where there is a single canonical number.
- **Conservative averages** — DEFRA 2024 for travel, US EEIO v2.0 for spend-based — for anything where the "right" number depends on context.

There are no factors I invented. Every number in `STATIONARY`, `MOBILE`, `REFRIGERANTS`/`GWP`, `PROCESS`, `GRIDS`, `THERMAL`, `TRAVEL`, `WASTE`, `SPEND` is traceable to a public-domain government or scientific source. Before using for regulated disclosure (CDP, CSRD, TCFD, SEC climate rule, SBTi), users should re-verify against the most current edition of the relevant factor set — factors update annually.

## Scope 3 design tension

Scope 3 has fifteen categories, each of which can use multiple methodologies (spend-based, activity-based, hybrid, supplier-specific). The natural temptation is to build a dedicated UI per category — a "business travel" page, a "purchased goods" page, etc.

Decided against that, because:
1. The category list is canonical (15 numbered slots) and users need to see relevance/relative size at a glance.
2. The *methods* are common across categories (most categories support spend-based; many support activity-based).
3. A unified add-line interaction with a method selector keeps the UI thin and makes the quick-jump grid usable as a navigator.

Result: one ledger table per category with a `method` column and a `+ Add line` row that lets the user pick spend / travel / waste / custom on the fly. The trade-off is that the column headers are slightly generic ("Activity / Spend", "Quantity") rather than category-tailored.

## What was deliberately left out

- **Authentication / multi-user** — out of scope for a single-file tool. JSON export is the bridge to persistence.
- **Backend storage** — same reason. The user's data never leaves their browser.
- **Forecasting / target setting** — the tool is an inventory instrument, not a planning tool. Add a separate skill / sheet for SBTi target-setting if needed later.
- **Supplier-specific factor library** — there are tens of thousands of these. The custom factor input is the extension point.
- **Audit-trail / verification workflow** — would need backend.

## Future work, in priority order

1. **`localStorage` persistence** — currently a refresh wipes the inventory. A simple opt-in `localStorage` autosave would help.
2. **Per-row notes/citations** — let users annotate why a particular factor was chosen, for audit.
3. **Equity-share consolidation mode** — toggle that prompts for ownership percentages.
4. **Uncertainty band rollup** — propagate ±x% per category into a confidence interval on the grand total.
5. **PDF export** — currently the print-ready HTML report works via browser print-to-PDF; a real PDF export library would be nicer.
6. **More refined eGRID factor refresh** — eGRID 2023 (released late 2024/2025) should replace the current 2022 numbers when available.
7. **GHG Protocol Land Sector and Removals Guidance** — once finalised, add support for carbon removals and biogenic accounting fields.

## Lessons / things worth remembering

- For tools in a regulated/standardised domain, *methodological correctness* beats UI polish. Get the factors right first; polish second.
- Scope 3 is where almost all the emissions usually are. Make it as low-friction to populate as possible (hence the quick-jump grid + method selector).
- "Comprehensive" beats "minimum viable" when the user explicitly asks for comprehensive — don't gate features behind future iterations.
- Single HTML file with CDN fonts is an underrated deliverable shape: no build, no install, hostable anywhere static, indexable by GitHub Pages.
