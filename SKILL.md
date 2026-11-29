---
name: stem-racing-pro-regs
description: Guide, audit, and answer questions for STEM Racing USA Professional Class teams using the 2026-27 Competition Regulations (Ver. 2), 2026-27 Technical Regulations (Ver. 1), Phantom Racing's prior-season portfolios, and Team Hydron Australia's World Finals portfolios as references. Use whenever the user asks about STEM Racing USA Pro rules, car technical regulations, scrutineering tolerances, dimensional limits, Halo/wheel/tether safety tests, Regional or National Finals scoring, point breakdowns, portfolio page limits, engineering drawings, submission deadlines, penalties, pit display specs, verbal presentations, racing formats, or drafting/auditing Enterprise, Project Management, or Design and Engineering portfolios.
---

# stem-racing-pro-regs

Apply the official STEM Racing United States Competition Regulations (2026-27 Season, Ver. 2, dated November 15, 2026) and Technical Regulations (2026-27 Season, Ver. 1, dated June 1, 2026) for Professional Class to answer rules questions, audit team deliverables and car designs, and build pre-competition checklists. Always distinguish between Regional Finals and National Finals rules because page limits, racing formats, and judging formats differ significantly.

## When to Use

- Answering questions about STEM Racing USA Pro Class scoring, tie-breakers, or judging categories
- Auditing car CAD/engineering drawings and physical specs against 2026-27 Technical Regulations (Articles T1–T10)
- Auditing portfolios, car submissions, or pit display plans for Competition Regulation compliance
- Checking submission deadlines, file naming conventions, or penalty risks
- Planning Regional Finals vs. National Finals preparation and racing strategy
- Drafting or benchmarking Enterprise, Project Management, or Design and Engineering portfolios against Phantom Racing's prior-year work and Team Hydron's World Finals examples

## Reference Files

Load relevant files via `get_skill_resources` when verifying exact clauses, dimensional diagrams, score card KPIs, checklists, or benchmarking structure, depth, visuals, and technical rigor:

- `references/STEMRacing_PRO_COMP_REGS-26-27v2.pdf`: Complete official STEM Racing USA Professional Class Competition Regulations (2026-27, Ver. 2, dated November 15, 2026), including Articles C1–C13, Engineering Drawings mandatory 14-page Table of Contents, all 2026-27 judging score cards, Race Procedure flowchart, Regional/National submission checklists, Regional Pit Display Plan template, and National Pit Display dimensions.
- `references/STEMRacing_PRO_TECH_REGS-26-27V1.pdf`: Complete official STEM Racing USA Professional Class Technical Regulations (2026-27, Ver. 1, dated June 1, 2026), including Articles T1–T10, General/Safety/Performance rule classifications, Proportional Penalty (`PP+`) rules, Halo Deceleration System & pocket dimensions, wing/wheel/tether/chamber specs, and Appendices i–ix.
- `references/Enterprise_Portfolio.pdf`: Phantom Racing's 11-page National Finals Enterprise Portfolio (Team Identity, Marketing, Digital Media, Sponsorships, Sustainability, Pit Display).
- `references/Phantom_Project_Management_Portfolio.pdf`: Phantom Racing's 7-page Project Management Portfolio (Project Initiation, Charter, WBS, CPM, Gantt, Finances/Resource Management, RACI, Risk Matrix, Quality Management, Status Reports).
- `references/Hydron_Enterprise_Portfolio.pdf`: Team Hydron Australia's 11-page World Finals Enterprise Portfolio (benchmark for brand guidelines, marketing funnel, bespoke sponsor ROI hierarchy, 9-platform digital media KPIs, ISO 14001/26000 sustainability, and carbon credits).
- `references/Hydron_Project_Management_Portfolio.pdf`: Team Hydron Australia's 7-page World Finals Project Management Portfolio (benchmark for three-point BAC estimation, cashflow diagrams, projectized team structure, Delphi risk register, and variance analysis).
- `references/Hydron_Design_Engineering_Portfolio.pdf`: Team Hydron Australia's 11-page World Finals Design and Engineering Portfolio (benchmark for Python mathematical race modeling, bearing/wheel testing, CFD/FEA/wind tunnel validation, G1 surface continuity, CAM/CNC tolerances, and assembly jigs).

## Workflow

1. **Identify the competition stage first.** Clarify or state whether the rules apply to **Regional Finals** (885 total points, closed judging, Time Trials only) or **National Finals** (1,010 total points, live interviews and Q&A, Reaction + Knock-Out Racing).
2. **Apply the exact scoring, technical, and deliverable rules below.** Never mix Regional and National page limits or car counts. Consult `references/STEMRacing_PRO_COMP_REGS-26-27v2.pdf` and `references/STEMRacing_PRO_TECH_REGS-26-27V1.pdf` via `get_skill_resources` whenever exact clause wording, diagrams, or scorecard criteria are needed.
3. **Reference prior team work and benchmarks when relevant.** Use Phantom Racing's portfolios to preserve team branding, structure, and continuity, and use Hydron's portfolios as high-bar World Finals benchmarks for analytical depth, while ensuring any new submission meets the current 2026-27 page limits and rules.
4. **Flag penalty triggers proactively.** Call out high-impact penalties (late submissions, non-highlightable PDFs, edited Regional videos, adult interference, Safety test failures, or Performance regulation violations) whenever reviewing a team's plan, car CAD, or files.

## Technical Regulations & Car Specifications (2026-27, Ver. 1, Articles T1–T10)

All dimensions and weights are absolute minimums/maximums inclusive of paint and decals (T2.7). Technical rules are classified as **GENERAL**, **SAFETY** (must pass to be safe to race), or **PERFORMANCE** (non-compliance disqualifies the car from Fastest Car and Best Engineered Car, plus +0.5s/round Knock-Out penalty per C3.6.2). Proportional Penalties (`PP+`, T2.5.2) round up non-compliance to the next 1.0 mm or 1.0 g.

### 2026-27 Technical Updates

- **Car deceleration system removed:** All teams must use the universal **Halo deceleration system** (T1.21, T4.4, Appendix vii & ix).
- **T1.10 / T3.9:** Tether line guide definition updated; Tether Line Guides (max 2 front, 2 rear) added to permitted replacement components.
- **T4.4.6:** Halo Safety Test 2 added (300 g static load on front edge of Halo).
- **T4.6:** `+/-10 deg` to vertical reference plane requirement removed for STEM Racing logo decal.
- **T5.1 / T5.2:** Cartridge chamber diameter **18.0–18.5 mm** (T5.1); distance from track surface **30.0–40.0 mm** (T5.2).
- **T7.13:** Wheel safety test load updated to **200 g** per wheel (requires 1.5 mm x 1.5 mm inner corner clearance).

### Core Car & Body Limits (Articles T3–T6)

- **Fully assembled car (T3):** Width **65.0–85.0 mm** (`PP+`, 5 pts/mm); Height **max 65.0 mm** with full 8 g cartridge (`PP+`, 5 pts/mm); Weight **min 50.0 g** excluding cartridge (`PP+`, PERFORMANCE, 10 pts/g, ballast added at 0.2 g per 0.1 g under); Track clearance **min 1.5 mm** (`PP+`, 10 pts/mm).
- **Body & Virtual Cargo (T4.1–T4.3):** Single continuous CNC-machined official Model Block piece rear of Reference Plane A (16.0 mm ahead of front axle); Virtual Cargo (min 60 mm x 55 mm x 10 mm) wholly encompassed between front and rear axles and highlighted/dimensioned in drawings (25 pts PERFORMANCE).
- **Halo & Helmet (T4.4–T4.5):** Unmodified universal Halo & Helmet required. Halo circular notch center **34.0 mm ± 1.0 mm** above track (pocket bottom at **24.0 mm**, cut with ≤1/4" ball nose to 3.175 mm depth). Must pass Halo Safety Test 1 (2 kg at notch, SAFETY) and Test 2 (300 g at front edge, SAFETY).
- **Decals & Team Number (T4.6–T4.8):** Two `30.0 x 15.0 mm` (+0.1 mm) STEM Racing logo decals (Car A, Car B, or blank for display; 5 pts each if missing). Team number min **8.0 mm** text height on body between Halo front edge and Ref Plane A (2 pts). Max decal thickness **0.5 mm** (5 pts).
- **Cartridge Chamber (Article 5):** Diameter **18.0–18.5 mm** (SAFETY, 5 pts); Track height **30.0–40.0 mm** (`PP+`, 5 pts/mm); Depth **45.0–58.0 mm** (SAFETY, 5 pts); Angle **-3° to +3°** (SAFETY, 5 pts); Safety zone **min 3.0 mm** thick, unpainted internal surface (SAFETY, 10 pts); Protrusion **min 5.0 mm** radially visible (`PP+`, PERFORMANCE, 10 pts/mm).
- **Tether Line Guides (T6):** Exactly 2 closed guides (≤10.0 mm ahead of front axle, ≤10.0 mm behind rear axle, SAFETY 10 pts); Internal diameter **3.0–6.0 mm** (SAFETY, 5 pts); must pass **200 g** suspension test (SAFETY, 10 pts).

### Wheels & Wings (Articles T7–T9)

- **Wheels (T7):** 4 cylindrical wheels; Opposing wheel inner distance min **38.0 mm** front / **30.0 mm** rear (`PP+`, PERFORMANCE, 2.5 pts/mm/axle); Wheelbase **120.0–140.0 mm** (`PP+`, PERFORMANCE, 5 pts/mm); Track contact width min **13.0 mm** front / **17.0 mm** rear (`PP+`, PERFORMANCE); Diameter **28.0–34.0 mm** (`PP+`, PERFORMANCE); All 4 must touch track, rotate freely at **≤3°** incline, pass **200 g** wheel safety test (SAFETY), and meet top/bottom/side/front (max 20.0 mm obstruction height) visibility rules.
- **Front Wing & Nose (T8):** Forward of Reference Plane A; Max overhang **40.0 mm**; Nose/wing support max **25.0 mm** high and **±15.0 mm** wide; Wing/end plates max **20.0 mm** high when wider than ±15.0 mm; Span **min 50.0 mm** (or two ≥25.0 mm segments, `PP+`, PERFORMANCE, 2 pts/mm); Chord **15.0–25.0 mm** (up to 3 overlapping elements, `PP+`, PERFORMANCE); Thickness **2.0–6.0 mm** (`PP+`, PERFORMANCE); Clear airflow **min 5.0 mm** spherical ball test (PERFORMANCE, 5 pts); Unobstructed in front view (PERFORMANCE, 10 pts).
- **Rear Wing (T9):** Wholly rear of Reference Plane B (16.0 mm behind rear axle); Max overhang **40.0 mm**, max height **65.0 mm**; Single unbroken span **min 50.0 mm** (`PP+`, PERFORMANCE, 2 pts/mm); Chord **15.0–25.0 mm** (up to 2 overlapping elements, `PP+`, PERFORMANCE); Thickness **2.0–6.0 mm** (`PP+`, PERFORMANCE); Max height deviation **15.0 mm** (`PP+`); Clear airflow **min 5.0 mm** (PERFORMANCE, 5 pts); Unobstructed in front view (PERFORMANCE, 10 pts).

## Competition Structure and Scoring (Article C3)

- **Team size:** 3 to 6 core student members. Only core members may represent the team at registration, pit display setup, scrutineering review, verbal presentation, judging interviews, Safe/Fit to Race fixes, racing, and direct communication with the Chair of Judges or Event Directors.
- **Judging format:** Teams rotate through 20-30 minute sessions across two parallel streams (Stream A and Stream B).
- **Tie-breaker:** Overall Champions are decided by highest total points; ties break by **highest Time Trial score**. The Chair of Judges' decision is final.

### Point Breakdown (Article C3.5)

- **Specification and Scrutineering (170 pts):** Specifications (100) + Scrutineering Scoresheet (60) + Self-Scrutineering Bonus (10, awarded if within 10% of judges' score).
- **Design and Engineering (180 pts):** Design and Engineering Portfolio (180).
- **Project Management (90 pts):** Project Management Portfolio (90).
- **Enterprise (180 pts):** Enterprise Portfolio Only Assessment (100) + Team Identity (20) + Pit Display (60).
- **Verbal Presentation (140 pts):** Verbal Presentation (140).
- **Racing (115 pts Regionals / 250 pts Nationals):**
  - Time Trials: 105 pts (Regionals and Nationals; 4 races total, 2 per lane, automatic launch at Regionals).
  - Reaction Racing: 0 pts (Regionals) / 105 pts (Nationals, manual/driver launch).
  - Knock-Out Racing: 0 pts (Regionals) / 30 pts (Nationals, manual/driver launch, 1 race per lane per round).
  - Fastest Car Bonus: 10 pts (Regionals and Nationals).
- **Team Video Challenge (10 pts Regionals / 0 pts Nationals):** Best Team Video Challenge Bonus (10).

## Submission Requirements and Deadlines (Article C2.10)

### Deadlines and PDF Formatting

- **Regional Finals online deadline:** Wednesday, December 2, 2026 at 11:00 PM EST (cars + checklist must arrive by November 25, 2026).
- **National Finals online deadline:** Monday, April 5, 2027 at 11:00 PM (23:00) EST.
- **PDF rules:** Submit separate single PDF files (max 75 MB each), with **highlightable text**, matching hard-copy content and format.
- **File naming:** `your_team_number_team_name_<element>.pdf` (suffixes: `_engineering.pdf`, `_projectmanagement.pdf`, `_enterprise.pdf`, `_engineering_drawings_renders.pdf`, and `_pit_display_plan.pdf` for Regionals).

### Regional Finals Mandatory Elements

- **Car:** 1 race car (mailed in, arriving by Nov 25, 2026) + Car Submission Checklist with official Model Block holographic sticker.
- **Digital Portfolios (Tabloid 11" x 17", Articles C2.10.2, C5.5, C6.5, C7.5):** Design and Engineering max 7 pages (1 cover + 6 content); Enterprise max 7 pages (1 cover + 6 content); Project Management max 5 pages (1 cover + 4 content). Judges only review the first 7/7/5 pages if a portfolio exceeds the limit.
- **Engineering Drawings and 3D Renders:** Digital PDF (max Letter 8.5" x 11") plus physical copy mailed with the car; 14 pages following the Appendix 1 mandatory Table of Contents.
- **Verbal Presentation:** Max 10-minute, single-take (unedited) video uploaded as an unlisted YouTube link by December 2 at 11:00 PM EST.
- **Other:** Pit Display Plan (max 3-page template PDF in place of physical display), 45–60s horizontal 16:9 .mp4 Team Video Challenge submission (max 100 MB), digital team logo, and optional Self-Scrutineering Sheet.

### National Finals Mandatory Elements

- **Cars and Machining Samples:** 3 identical cars (2 race cars A and B with optional replacement parts + 1 display car), plus 1 fully machined, unfinished, unassembled model block car body and 1 unfinished, manufactured Halo (identical to Cars A and B).
- **Hard Copy and Digital Portfolios (Tabloid 11" x 17", Articles C2.10.2, C5.5, C6.5, C7.5):** 2 identical hard-copy sets each (1 submitted, 1 in pit display) plus digital PDFs. Design and Engineering max 11 pages (1 cover + 10 content, single-sided or 5 double-sided sheets); Enterprise max 11 pages (1 cover + 10 content, single-sided or 5 double-sided sheets); Project Management max 7 pages (1 cover + 6 content, single-sided or 3 double-sided sheets). Judges only review the first 11/11/7 pages if a portfolio exceeds the limit.
- **Engineering Drawings and 3D Renders:** 1 hard copy (landscape Letter 8.5" x 11") + digital PDF; 14 pages following the Appendix 1 mandatory Table of Contents.
- **Live Elements:** Physical Pit Display (8 ft wide x 8 ft tall x 3 ft deep per Appendix 7, top 12" front fascia reserved for STEM Racing), live 10-minute Verbal Presentation (2-minute setup, 1-minute warning), laptop with all CAD data and CAD software for judging, Project Submission Checklist with 3 holographic stickers, digital team logo, and optional Self-Scrutineering Sheet.

## Key Rules, Penalties, and Procedures

- **Late online submissions (C2.10.3):** 50-point penalty per day late.
- **Non-highlightable PDFs (C2.10.3):** Penalty of up to 20 points. Export natively from design software rather than rasterizing text into images.
- **Edited Regional Verbal Presentation (C2.10.5):** Any video editing or cuts result in a 20-point penalty. Record in one continuous take.
- **Adult and support-member interference:** Support students or adults influencing judging or violating core-member rules (C2.1.4) incur up to a 50-point penalty. Lead Adults interacting with the team, judges, or judging process during scheduled judging (C2.4.2) incur a 10-point penalty.
- **Brand identity (C2.2):** Do not use Formula One word marks (such as F1, FORMULA 1, or GRAND PRIX) in team names, logos, domains, or social handles. Teams may reuse the same name, logo, and primary brand identity for at most 4 consecutive seasons.
- **Performance violations (C3.6.2):** Non-compliance disqualifies the team from Fastest Car and Best Engineered Car, and adds a +0.5-second penalty per round per violating car in National Knock-Out Racing.
- **Safe/Fit to Race fix (C4.5, Nationals only):** 20-minute pre-race service window to fix eligible violations for half the point penalty without a Safety infringement classification. Failure to fix bars the car from racing. No post-turn-in fixes are allowed at Regionals.
- **Trackside repairs and servicing (C10, Nationals only):** Trackside repairs over 30 seconds or using non-defined parts incur 5 points (waived if damage was not from engineering deficiencies, or during knock-out/final races). Scheduled servicing (15-20 min, max 2 team members, no body modifications) incurs 5 points per minute late.
- **Appeals and protests (C4.6, C11):** National scrutineering appeals are due in writing to the Chair of Judges within 2 hours of the specification review session. All protests must be submitted in writing on the official form by the team manager. Unsuccessful protests/appeals incur a 15-point penalty (C11.3).

## Gotchas

- Do not apply National Finals portfolio page limits (11/11/7) to Regional Finals submissions (7/7/5), or teams will exceed the page cap.
- Do not confuse the Engineering Drawings size (Letter 8.5" x 11") with Portfolio size (Tabloid 11" x 17").
- Do not forget the 10-point Self-Scrutineering Bonus: encourage teams to submit the optional Self-Scrutineering Sheet if they can score within 10% of the judges' mark.
- Reference portfolios contain "F1" and "F1 in Schools" terminology; remind teams that Article C2.2 prohibits Formula One word marks (F1, FORMULA 1, GRAND PRIX) in team names, logos, domains, and social handles.
