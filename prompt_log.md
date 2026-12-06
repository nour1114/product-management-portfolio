# Prompt log - Shifa Health AI triage discovery

Transparency note: this log records how an AI assistant (Claude) was used in this project, written from the working session. The prompts are summarised, not verbatim transcripts, except where quoted. No web access was available, so external claims were NOT checked against primary sources; they are labelled Unverified in the deliverables.

---
## 0. One-page note: how I use AI in this discovery

**Where I use it.** First drafts and structure: reading and clustering interviews, drafting personas, risk lists, model scaffolding, document and deck layout. Calculations are re-done from the raw files, not taken from chat text.

**What I never delegate.**
- The go / change / no-go recommendation and the stop rules.
- Anything clinical: red-flag logic, thresholds, when to block a booking, what the product may say about health. These go to a doctor (medical advisor) for review.
- Legal reading of Law 151 of 2020 and of device or health-software rules (counsel).
- Deciding which numbers are facts and which are assumptions.
- Quotes: every quote is copied from the transcript, never generated.

**How I verify.**
1. Every figure gets a tag: Data (from client files, recomputed), Verified (source checked), Unverified, Assumption.
2. Re-compute from the CSVs; recalculate the workbook; add cross-checks inside the workbook.
3. Check each persona claim against a quoted line and an interview ID.
4. Ask the AI to critique its own output, then check the critique against the data.
5. Keep a list of what the AI got wrong (below) and fix it.

---
## 1. Data profiling (metrics file)
**Prompt (summary):** Profile app_metrics_monthly.csv: growth, waits, NPS, unnecessary share, churn, price, and relationships between them. Check that revenue equals consultations x price.
**AI output:** trend table; correlations (wait vs NPS about -0.75; wait vs churn about 0.2); unnecessary share about 30-31%.
**Verification:** recomputed in Python and again by formulas in the workbook's Data sheet.
**Corrections / findings:**
- Revenue is not consultations x price: it is about 96-97% of it (287 vs 300 EGP in recent months). The model uses realised revenue per consultation.
- The unnecessary share is flat, not rising, which changes the story from 'getting worse' to 'persistent cost that scaled with volume'.
- Wait time is not linked to churn in this data, so 'shorter waits retain users' is flagged as an assumption.

## 2. Problem statement, riskiest assumptions, success metrics
**Draft v1 prompt:** "Write a problem statement for Shifa's triage idea." 
**Critique:** too generic; no evidence, no numbers, no distinction between safety, value and feasibility risks.
**Refined prompt (summary):** Persona: senior PM for a telemedicine app. Task: write one problem statement tied to the metrics and interviews; list the riskiest assumptions with evidence and a cheapest test; propose metrics in layers (safety first). Context: the metrics profile, the eight interviews, market_notes.md. Do not make clinical claims.
**Verification:** each number traced to the Data sheet; each evidence line traced to an interview ID.
**Result:** strategy document section 2.

## 3. Interview clustering (affinity map)
**First pass:** cluster by surface topic.
**AI first-pass errors found on review** (also in strategy section 4):
- Turned one-off 'surprising habits' (screen-recording, calls while driving, ChatGPT for greetings) into themes.
- Treated 'doctors' as one group; Dr. Amr and Dr. Reem differ on what AI may do.
- Mixed pharmacist, insurer and nurse in with patients; nurse evidence is second-hand.
- Labelled the findings 'distrust of AI'; in fact 8 of 8 accept routing and 8 of 8 reject diagnosis or treatment advice.
- Missed that five interviews (01, 04, 05, 07, 08) open with a 'last Tuesday' incident.
- Took quoted prices (300-650 EGP) at face value although the metrics list 300 EGP.
**Second pass prompt (summary):** Re-read each transcript; count a theme only if a line supports it; give the interview ID; separate patient, clinician and payer evidence; label second-hand evidence.
**Verification:** theme counts were re-checked line by line.

## 4. Market sizing and alternatives
**Prompt (summary):** Build a TAM/SAM/SOM funnel starting from market_notes.md. Mark every figure Verified, Unverified or Assumption. Map alternatives from the notes and the interviews.
**AI output:** funnel with 107M x 62% x 70% = 46.4M; 5% health-app share; SOM from Shifa MAU.
**Verification and decisions:**
- 107M, 60-80% smartphone penetration, and Law 151 of 2020 are carried as Unverified (source named in the notes; not opened).
- 62% adult share and 5% health-app share are Assumptions.
- 'USD 1.5 billion by 2030' is excluded (source and method unknown).
- EGP value uses the model's own gross benefit per session, and the text says it is a ceiling, not revenue.
**Still to do:** open CAPMAS and other primary sources; record URL and date.

## 5. Personas
**Prompt (summary):** Build three to four personas only from the clustered evidence; every persona needs two direct quotes with interview IDs; separate second-hand signals.
**Verification:** each quote copied from user_interviews.md and spot-checked for exact wording.

## 6. Strategy: positioning, OKRs, roadmap, release 1 scope
**Prompt (summary):** Write a positioning statement that stays inside what the interviews accept (route, never diagnose); two first-year OKRs with baselines; a now/next/later roadmap; and an explicit would / would not list for release 1.
**Check:** each 'would not' traced to an interview line; clinical decisions (whether to block booking, thresholds) left to the medical advisor.

## 7. Financial model
**Prompt (summary):** Build a 36-month model in Excel. One Assumptions sheet drives all numbers; three scenarios; unit economics per triage session; break-even; sensitivity on adoption x LLM cost. Use cost_assumptions.csv; label benefit levers as assumptions.
**Draft problems found and fixed:**
- First check cell in the Sensitivity sheet pointed at the wrong row, so the cross-check showed a 402,251 EGP difference. Repointed; difference now 0.
- Recalculation: 3,873 formulas, 0 errors. A scan found no typed numbers outside the Assumptions and Data sheets (apart from month numbers).
- Modelling choice that changed the answer: avoided consultations lose contribution margin, so the diversion effect is negative. An early draft that counted avoided consultations as savings would have shown the feature as profitable.
- Added closed-form 'needed' rows (insurer fee, booking uplift) so the board sees what would have to be true.
**Not delegated:** choosing the scenario values and labelling them as assumptions.

## 8. Risk register
**Prompt (summary):** List feasibility risks across clinical safety, model errors, data protection, doctor acceptance and insurer requirements, each with mitigation and owner role.
**Check:** each risk linked to an interview or model finding; legal items marked 'not verified'; clinical items marked for doctor review.

## 9. Board deck and document review
**Prompt (summary):** Turn the findings into 12 slides; every slide's numbers must come from the model or the data.
**Review findings after reading the strategy PDF:**
- A sentence said 'higher adoption makes the result worse'. The sensitivity table shows adoption helps while LLM cost is below about 1.46 EGP per session and hurts above it. Corrected.
- 'Evening-era wait' implied evening data that the file does not contain. Changed to 'average wait'.

## 10. Open items (not done)
- Verify CAPMAS figures, smartphone penetration and Law 151 provisions at the source.
- Doctor review of every red-flag and 'would not' statement.
- Insurer fee evidence; pilot measurements to replace all benefit-lever assumptions.
