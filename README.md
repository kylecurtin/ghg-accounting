# The Carbon Ledger

A comprehensive, single-file greenhouse-gas accounting instrument that calculates a full corporate emissions inventory across all three GHG Protocol scopes — direct, energy, and value chain.

**Live demo:** https://kylecurtin.github.io/ghg-accounting/

No build step, no install, no backend. Open `index.html` and start counting carbon.

---

## What it covers

### Scope 1 — Direct emissions
- **Stationary combustion** — 15 fuel types (natural gas in 4 units, diesel, fuel oil №2 / №6, propane, kerosene, coal in 3 ranks, biomass, biogas, hydrogen)
- **Mobile combustion** — 14 vehicle/fuel combinations (gasoline, diesel by vehicle class, jet fuel, avgas, marine residual, LPG, CNG, LNG, biodiesel B100, ethanol E100, on-site EV charging)
- **Fugitive emissions** — 22 refrigerant species with IPCC AR5 100-yr GWPs (R-410A, R-134a, R-22, R-404A, R-407C, R-32, low-GWP HFOs like R-1234yf/ze, natural refrigerants R-290 / R-744 / R-717, plus SF₆, NF₃, CF₄, C₂F₆, C₃F₈)
- **Process emissions** — 10 industrial processes (cement clinker, lime, BOF & EAF steelmaking, primary aluminium, ammonia, nitric & adipic acid, glass, pulp & paper)

### Scope 2 — Indirect energy
- **Purchased electricity** with **78 grid factors**: all 26 US EPA eGRID subregions + the US national average, plus 50+ country factors from IEA 2023
- **Dual reporting** per the 2015 Scope 2 Guidance — location-based and market-based totals computed in parallel; per-site market factor overrides the grid average to credit PPAs / RECs
- **Purchased steam, heat, and cooling** in multiple units (MMBtu, klb, ton-hours)

### Scope 3 — Value chain
All **15 categories** of the GHG Protocol Scope 3 Standard:

| # | Category | # | Category |
|---|---|---|---|
| 1 | Purchased goods & services | 9 | Downstream transportation |
| 2 | Capital goods | 10 | Processing of sold products |
| 3 | Fuel & energy related | 11 | Use of sold products |
| 4 | Upstream transportation | 12 | End-of-life treatment |
| 5 | Waste generated in operations | 13 | Downstream leased assets |
| 6 | Business travel | 14 | Franchises |
| 7 | Employee commuting | 15 | Investments |
| 8 | Upstream leased assets | | |

Three calculation methods per line item:
- **Spend-based** — USD × EEIO factor across 15 spend categories
- **Activity-based** — physical units × factor (19 travel modes, 12 waste streams)
- **Custom** — user-supplied factor for bespoke methodologies

### Reporting & analysis
- **Intensity metrics** — tCO₂e per FTE, per million USD revenue, per m² floor area
- **Scope distribution donut** + top-10 source ranking
- **Year-over-year stacked-area chart** driven by user-saved snapshots
- **Exports** — JSON (full structured inventory), CSV (line-item ledger), and a print-ready HTML report
- **Industry templates** — Tech/SaaS, Manufacturing, Professional Services, Retail, Healthcare — each loads a representative inventory so you can see the tool in action across operational footprints

---

## Emission-factor sources

| Domain | Source |
|---|---|
| US fuel combustion (stationary & mobile) | EPA *Emission Factors for GHG Inventories* — April 2024 |
| US electricity grids | EPA eGRID 2022 |
| International electricity | IEA Emissions Factors 2023 |
| Travel & transport | UK DEFRA / BEIS GHG Conversion Factors 2024 |
| Refrigerants (GWPs) | IPCC AR5 — 100-year horizon, without climate-carbon feedbacks |
| Industrial processes | IPCC 2006 Guidelines (Volume 3) — default factors |
| Spend-based Scope 3 | US EEIO v2.0 supply-chain factors |
| Waste | EPA WARM Model + DEFRA waste factors |

---

## Methodology notes

- **Boundary** — Operational control is the default consolidation approach. Equity-share can be applied by editing input data.
- **Gases** — All seven Kyoto gases: CO₂, CH₄, N₂O, HFCs, PFCs, SF₆, NF₃. AR5 100-yr GWPs.
- **Biogenic CO₂** — Combustion CO₂ from biomass, biogas, and biofuels is reported separately and excluded from the main inventory total per the GHG Protocol; fossil CH₄ and N₂O from biofuel combustion remain in scope.
- **Scope 2 dual reporting** — Location-based uses the regional grid factor. Market-based falls back to the location factor unless a site-specific market factor is entered (set to 0 to credit a 100% renewable PPA).
- **Data quality** — Activity-based methods are generally lower-uncertainty than spend-based estimates. Rough envelopes: ±5% metered fuel/electricity, ±15–25% activity-based travel, ±30–50% spend-based purchasing. For Scope 3 categories 1, 2, and 11, supplier-specific factors are preferred where available.

---

## Using the tool

1. **Set the organisation profile** in the masthead strip — entity name, sector, reporting year, headcount, revenue, floor area. Intensity metrics update automatically.
2. **Work through Scopes 1 → 2 → 3** using the section navigator. Add or remove line items freely; the running total in the sidebar updates on every keystroke.
3. **Load an industry template** from the sidebar (`Load Industry Template`) to pre-populate the inventory with a realistic example for the chosen sector.
4. **Save a snapshot** of the current year (`Save Year Snapshot`) — this lets the Year-over-Year section build a trend chart over multiple reporting years.
5. **Export** as JSON, CSV, or a print-ready HTML report from the sidebar.

All data lives in memory in a single browser tab. There is no backend, no analytics, no telemetry. Refresh the page and the inventory resets to defaults. Use the JSON export if you want to persist work between sessions.

---

## Customisation

Want to add a fuel type, a refrigerant, a grid region, or a new spend category? Each lookup table lives near the top of the `<script>` block in `index.html`:

| What | Constant |
|---|---|
| Stationary fuels | `STATIONARY` |
| Mobile fuels | `MOBILE` |
| Refrigerants | `REFRIGERANTS` + `GWP` |
| Process emissions | `PROCESS` |
| Electricity grids | `GRIDS` |
| Steam / heat / cooling | `THERMAL` |
| Travel modes | `TRAVEL` |
| Waste streams | `WASTE` |
| Spend categories | `SPEND` |

Append a record in the same shape as the existing entries — the rest of the UI (selectors, calculation, totals, exports) picks it up automatically.

---

## License

MIT — use, modify, share. Emission factors are reproduced from public-domain government sources (EPA, IPCC, DEFRA, IEA national reporting) but should be verified against the most current edition before being used for regulated disclosure.
