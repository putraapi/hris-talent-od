# HRIS: Talent and OD prototype

Interactive single-file prototype (`index.html`) for the Talent Management and OD modules of the HRIS revamp:

- **Performance (non-delivery):** yearly cycle, KPI cascade (company > department > person), scorecards, calibration, HR settings
- **Career and 9-box**, **PIP**, **IDP** (70-20-10), **Engagement survey**

Open `index.html` in a browser. All people, KPIs, scores and survey results are sample data, and changes reset on reload.

## Non-delivery scoring

Final score (0 to 100) = 70% individual (70% individual KPI + 30% competency) + 20% department KPI + 10% company KPI.

- KPI progress = (current − start) ÷ (target − start), capped at 120%, then converted to a 1 to 4 rating.
- Ratings convert to a score as rating ÷ 4 × 100.
- The final score maps to a tier (A to D) that drives merit. Tier bands and merit figures are placeholders until HR confirms them.

Delivery scoring (Pearl 360) is planned for the next iteration.

Link testing: https://putraapi.github.io/hris-talent-od/
