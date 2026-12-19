# Advanced Excel MIS Internship — Submission Report

## 1. Deliverables Included
- `MIS_Operations_Reporting_Workbook.xlsx` — Formula workbook containing `README_Documentation`, `Raw_Data`, `SUMIFS_Summary` (dynamic `COUNTIF`/`SUMIFS`/`SUMPRODUCT` + chart), `Power_Query_Setup` (M script + expected grouped output), and `Validation_Evidence` (5 automated reconciliation checks).
- `practice-data.csv` — Supplied practice dataset (160 records, 6 columns: `record_id`, `date`, `team`, `target`, `actual`, `cost`, `2026-01-01` to `2026-05-30`).
- `team_summary_chart.png` — Visual evidence of Target vs. Actual and Total Cost by team.

## 2. Tools & Workflow
1. **Ingest:** Loaded `practice-data.csv` into `Raw_Data` (`A1:F161`).
2. **Formulas:** Built team-level summaries in `SUMIFS_Summary` using `COUNTIF`, `SUMIFS`, `SUMPRODUCT`, variance (`Actual - Target`), attainment (`Actual / Target`), and cost efficiency (`Cost / Actual`).
3. **Power Query:** Documented the M query in `Power_Query_Setup` (`Csv.Document` -> `Table.PromoteHeaders` -> `Table.TransformColumnTypes` -> `Table.AddColumn` -> `Table.Group` by `team` -> `Table.Sort`).
4. **Validation:** Verified 5 reconciliation checks (`VAL-01` to `VAL-05`) in `Validation_Evidence` with `0` variance.

## 3. Assumptions & Limitations
- No missing values or duplicate `record_id` rows exist in the supplied dataset; 10 dates appear across multiple records.
- Update `File.Contents(...)` in the Power Query M script to your local folder path before clicking **Refresh All**.
- Expected Power Query table values are pre-populated for offline review; run a live refresh in Excel Desktop if your evaluator requires a cached PQ connection.

## 4. Hygiene & Privacy Confirmation
- Synthetic/practice dataset only; zero passwords, API keys, credentials, or real personal/student/customer data.
