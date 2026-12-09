# HRIS: Talent and OD prototype

Interactive single-file prototype (`index.html`) for the Talent Management and OD modules of the HRIS revamp:

- **Performance (delivery):** Pearl-based scoring, manager review, calibration, settings
- **Performance (non-delivery):** yearly cycle, KPI cascade (company > department > person), scorecards, calibration, HR settings, and a View as employee mode (overview of company OKR and their own department KPI, my review, my KPIs, self assessment)
- **Career and 9-box**, **PIP**, **IDP** (70-20-10)
- **Engagement survey**: twice a year (March, September), anonymous with department and length of service only; groups under 5 responses are combined into Other. Questionnaire builder with CSV import, action plans by department (head) and length of service (HR), measured again at the next survey

Open `index.html` in a browser. All people, KPIs, scores and survey results are sample data, and changes reset on reload.

## Roles (View as)

Both tracks have a View as menu: HR admin, department head, manager or employee.

- **HR admin:** everything, including the Company OKR tab: HR enters the OKRs the President Director and C-level set (with where the direction came from), re-targets them with a logged reason, updates values and removes them.

- **Employee:** overview (company OKR and own department KPI), my review, and either my KPIs and self assessment (non-delivery) or 360 reviews to give (delivery).
- **Manager:** everything an employee sees, plus My team to review direct reports.
- **Department head:** overview, and (non-delivery) a Department KPIs tab to add, edit, re-target and remove their department KPIs; target changes need a reason and are logged. Delivery utilisation comes from the PSOhub import. Heads also have My team to review their managers, Department to approve the reviews their managers wrote, and the final sign-off after HR locks calibration.
- Approval goes to the reviewer's own manager: the head approves reviews written by managers; reviews written by a head go to Anton Gunawan (sample name).

## Career and 9-box

- Yearly talent review after performance calibration is locked. View as HR admin, department head or manager; employees don't see their placement.
- **Performance axis:** two-year average of the 2025 and 2026 final scores (equal weight), mapped to tiers: tier 1-2 high, tier 3 moderate, tier 4-5 or none low. People without a 2025 score use 2026 only. HR uploads last year's results as a CSV (matched by employee ID, then name) and matches leftover rows by hand.
- **Potential axis:** five criteria rated 1 to 4 (learning agility, drive and aspiration, ability at the next level, influence and leading others, adaptability). Average 3.2 or more is High, 2.4 to below 3.2 Medium, below 2.4 Low. A 1 on any criterion caps potential at Medium, so one serious gap outweighs a high average.
- **Flow:** line manager proposes with evidence, department head agrees or sends back (skipped when the head is the line manager), HR calibrates and can change the level with a reason (also by dragging on the grid). Uncalibrated placements show with a dashed outline.
- **Mid-year check-in (July):** only people whose placement may be out of date (no 2025 score, promoted or moved, on a PIP, on the retention watch). The manager updates potential, flight risk and readiness, the head agrees, HR applies the changes to the 9-box.
- **Talent actions:** succession slate, promotion candidates (ready now), retention watch (medium or high flight risk), suggested PIP (Risk box) and IDP required (high potential without an IDP).

## PIP

- **View as:** HR admin, department head, manager or employee. Employees only see their own plan once HR has approved it.
- **Triggers (suggestions only):** final score under 50, the lowest tier (tier 5), or the Risk box on the 9-box. They are listed under Suggested; the line manager decides. A manager can also draft a plan for anyone at any time.
- **Approval:** the line manager drafts, the department head agrees (skipped when the head is the line manager), HR reviews, then the employee acknowledges. Head and HR can send it back with a reason. Acknowledging means the employee received and discussed the plan, not that they agree; their comment stays on the record. The plan starts on acknowledgement.
- **Length:** 60 or 90 days, check-ins weekly or every 2 weeks. A plan can be extended once, by 30 days.
- **Outcome:** successful, or unsuccessful. An unsuccessful plan needs a warning letter (SP 1, 2 or 3, with letter number and date) that HR records on the plan.
- Every step is logged in the plan's history.

## IDP

- **View as:** HR admin, department head, manager or employee.
- **Who needs one:** everyone with High potential on the 9-box (HR tracks this under High-potential coverage and can send a reminder). For everyone else an IDP is optional.
- **Flow:** the employee writes the plan (target role, aspiration, competency gaps, 70-20-10 actions) and sends it to their line manager, who approves it or sends it back with a reason. To add or remove actions later, the employee reopens the plan and the manager approves it again; ticking actions off needs no approval.
- **Yearly rhythm:** set in January after the talent review, July check-in by the manager (on track or behind), closed at year-end as achieved, partly achieved or not achieved. A plan started in December is for the next year.
- **Competency gaps** use the same 1 to 4 scale as the performance competencies; for a performance competency the level now comes from the manager's latest rating.
- Every step is logged in the plan's history.

## Non-delivery scoring

Final score (0 to 100) = 70% individual (70% individual KPI + 30% competency) + 20% department KPI + 10% company KPI.

- KPI progress = (current − start) ÷ (target − start), capped at 120%, then converted to a 1 to 4 rating.
- Ratings convert to a score as rating ÷ 4 × 100.
- Competency is rated by the line manager; the self rating is for the conversation only.
- The final score maps to five tiers, shared with delivery: tier 1 is 90 to 100 (merit 11%), tier 2 is 80 to below 90 (7%), tier 3 is 70 to below 80 (5%), tier 4 is 60 to below 70 (4%), tier 5 is 50 to below 60 (3%).
- Merit is fitted to a company-wide budget: every tier is scaled by the same factor so total merit equals the budget (down when over, up when under). Scores under 50 get no tier and no merit. The prototype weights by headcount and uses a sample 5% budget.

## Delivery scoring (Pearl)

Final score (0 to 100) = 70% individual + 20% team utilisation + 10% company KPI.

- Individual = 40% manager review (work delivered, quality, targets; written in this HRIS) + 60% 360 + CSAT score.
- 360 + CSAT score = 55% 360-degree assessment result (Pearl's four criteria) + 45% client CSAT, both on a 1 to 4 scale.
- 360 reviewers come from the PSOhub timesheet CSV: the 10 people with the most shared project hours (at least 40 hours together), line manager excluded.
- CSAT comes from a CSV of each person's overall score, worked out by the internal CSAT tool. Both CSVs are uploaded under Delivery > Data imports.
- Six delivery departments: Tech - Offensive Security, MSS, IT GRC, Security Solution, AiOps and DFIR. Each department's KPI is its own utilisation rate.
- View as an employee: an overview of company OKR and their own department's utilisation, their own review (scores hidden until results are shared, then a full breakdown and an acknowledgement) and the 360 reviews they owe colleagues.
- Team utilisation uses Pearl's step function: under 70% is 1, 70-79% is 2, 80-89% is 3, 90% and above is 4.
- Individual utilisation is context only; team utilisation is what counts.

Link testing: https://putraapi.github.io/hris-talent-od/

Presentation deck: https://putraapi.github.io/hris-talent-od/deck.html (arrow keys to move, F for full screen, print to save as PDF)
PowerPoint version: https://putraapi.github.io/hris-talent-od/talent-cycle-deck.pptx
