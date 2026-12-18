# Celtt Health Workflows Reference

Use these structures when executing one of the five `celtt-health` workflows. Always respond in the user's language and separate recorded facts from interpretation.

## 1. Health Review (`celtt-health-review`)

**Goal:** Concise personal overview of the latest records and notable signals.

**Recommended sequence (after consent):**
1. Call `list_lab_tests()` for inventory and `get_lab_results(limit=1)` for the latest date.
2. Fetch the latest date in full (`date_from == date_to`, `limit=200`).
3. Optionally call `get_insights()` to surface out-of-range markers and one-way trends; verify every insight against dated rows.
4. If `get_timeline` is exposed and within consent, fetch recent timeline/medication context.

**Output structure:**
- **Snapshot:** Latest collection date, number of results on that date, and total tracked tests.
- **Out-of-Range / Notable Findings (Latest Date):** Table or bullets with `Test | Value | Unit | Lab Reference | Note`.
- **Earlier Notable Context (Separate Section):** Clearly dated prior findings so older results are never confused with current ones.
- **Next Steps:** Brief, non-diagnostic reminder to review findings with a clinician.

For a simple retrieval request (e.g., "show my latest labs"), display every requested row with test name, value, unit, and lab reference range.

---

## 2. Lab Analysis (`celtt-lab-analysis`)

**Goal:** Explain one panel or specific biomarkers in plain, accessible language.

**Rules:**
- Explain what each marker generally measures in everyday terms.
- Compare each value **only** against the lab's own reference range on that row.
- Preserve inequality signs (`<0.5`, `>1000`), qualitative strings (`Positive`, `Reactive`, `Trace`), and exact units.
- If reference range or unit is missing, explicitly state "Reference range not recorded" / "Unit not recorded" instead of inventing standard ranges.
- Mention common non-diagnostic factors that can influence a test (e.g., fasting state, hydration, recent exercise, lab method) when helpful, without speculating on a diagnosis.

---

## 3. Trends (`celtt-trends`)

**Goal:** Compare longitudinal changes for one or more analytes safely.

**Rules:**
- Fetch full history for the target analyte via `get_lab_results(test_name=..., limit=200)` and filter out substring false positives (e.g., `Iron` vs `Total Iron Binding Capacity`, `Bilirubin Total` vs `Bilirubin Direct`).
- Sort comparable observations **oldest first**.
- Present: `Date | Value | Unit | Reference Range | Change vs Prior`.
- **Calculations:**
  - Absolute change: `new − old` (only when both are numeric and units match).
  - Percentage change: `100 × (new − old) / old` (only when `old > 0`, both numeric, and units match).
  - Skip calculations for censored values (`<`, `>`), zero/negative baselines, incompatible units, or uncertain equivalence.
- **Caution flags:**
  - Explicitly flag if units or reference ranges changed across dates (possible assay/lab change).
  - **Two points = change only.** Reserve the word "trend" for 3+ comparable dated points.

---

## 4. Doctor Visit Prep (`celtt-doctor-prep`)

**Goal:** Give the user a clear, calm, clinician-ready brief they can bring to an appointment.

**Rules:**
- Omit personal identifiers (full name, ID numbers, phone, email, address).
- Keep the output in chat only—do not export or write local files.
- **Structure:**
  1. **Recent Dated Evidence:** Key latest results and notable changes with exact dates, values, units, and lab ranges.
  2. **Context & User Concerns:** Current medications (if available from `get_timeline` or user) and symptoms/topics the user mentioned.
  3. **Questions for Your Doctor (3–5 max):** Specific, grounded questions tied directly to the dated findings (e.g., whether a repeat test, fasting check, or dose review is needed).

---

## 5. Data Quality (`celtt-data-quality`)

**Goal:** Identify structural gaps or inconsistencies in the user's stored lab records without altering them.

**Checks to run (over the consented dataset):**
- Count separately:
  - Rows missing `date`
  - Rows missing `unit`
  - Rows missing `referenceRange`
- Flag **possible duplicates** (same analyte, same date, identical value).
- Flag **conflicting values** (same analyte, same date, different numeric/text values).
- Flag **unit inconsistencies** (same analyte recorded with different units across dates, e.g., `ng/mL` vs `nmol/L`).
- Flag **naming fragmentation** (e.g., `Ferritin` vs `Serum Ferritin` vs `FERRITIN`).
- Always preserve and display original row values verbatim so the user can inspect and fix them in Celtt.
