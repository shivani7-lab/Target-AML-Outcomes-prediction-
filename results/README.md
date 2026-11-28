# Results of the SQL data preparation script

Output of `sql/TARGET_AML_model_table_analysis.sql`, run on the course MariaDB server
(phpMyAdmin, database `I501_Fall2026_rshirad_group04_db`) on 28 November 2026 (version V4).
Only summary counts are shown here.

## Cohort flow

| Step | Records |
|---|---|
| Rows in the five clinical spreadsheets | 2,698 |
| Distinct patient IDs | 2,144 |
| IDs with clinical data (30 empty rows removed), one row per ID | 2,114 |
| Unique children (22 TARGET-21 copies of TARGET-20 children removed) | 2,092 |
| Without APL (71 AAML0631 children removed) | 2,021 |
| **Under 18 = analysis data set** (137 aged 18 or over removed) | **1,884** |
| **Primary cohort** (66 censored before day 730 set aside for sensitivity analyses) | **1,818** |

## Part A: Explore the raw data

**1a. Rows and patients per file** (one row per patient in every file)

| File | Rows | Patients |
|---|---|---|
| Discovery | 465 | 465 |
| Validation | 626 | 626 |
| LowDepth | 449 | 449 |
| AAML1031 | 1,069 | 1,069 |
| Additional | 89 | 89 |

**1c. All five files together:** 2,698 rows, 2,144 unique IDs, 30 empty rows
(an ID but no clinical data: 12 in Validation, 18 in Discovery).

**3b. Patients shared between files**

| File A | File B | Shared patients |
|---|---|---|
| LowDepth | Validation | 363 |
| Discovery | Validation | 111 |
| Discovery | LowDepth | 110 |
| AAML1031 | Discovery | 4 |
| AAML1031 | Validation | 4 |
| AAML1031 | LowDepth | 2 |
| Additional | Discovery | 1 |

**4a. Patients whose files disagree**

| Field | Patients with a conflict |
|---|---|
| first_event | 3 |
| efs_days | 168 |
| npm1 | 7 |
| sex | 0 |
| age_days | 0 |
| trial | 0 |

The 3 first-event conflicts (TARGET-20-PAPXVK, -PARHKY, -PATDVM) are resolved by taking the
newest file first (LowDepth), which matches the GDC follow-up data (Step 6).

**4c. CNS disease reported "Yes"** (why CNS disease is not used as a predictor)

| File | Patients | CNS "Yes" | % |
|---|---|---|---|
| LowDepth | 449 | 32 | 7.1 |
| Validation | 614 | 41 | 6.7 |
| Discovery | 447 | 30 | 6.7 |
| AAML1031 | 1,069 | 1,023 | 95.7 |
| Additional | 89 | 34 | 38.2 |

## Part B: Refine the data

**Step 5. Merge:** 2,114 rows after merge = 2,114 unique IDs.

**Step 6. Validation against GDC:** 2,114 patients compared with the GDC `follow_up` file;
first event agrees for 2,114 (100%) and event-free survival days agree for 2,114 (100%).

**Step 7. Duplicate children:** 22 six-letter patient codes appear as both TARGET-20 and
TARGET-21 with the same first event and follow-up. Result: 2,092 unique children,
22 duplicate records.

| Trial | Children |
|---|---|
| AAML03P1 | 100 |
| AAML0531 | 776 |
| AAML0631 (APL) | 71 |
| AAML1031 | 1,078 |
| CCG2961 | 67 |
| **Total** | **2,092** |

## Part C: Model table checks

**C1. Records per exclusion step**

| Step | Records |
|---|---|
| Included (primary cohort) | 1,818 |
| Age 18 or over | 137 |
| APL (AAML0631) | 71 |
| Censored before day 730 | 66 |
| Duplicate record (TARGET-21 copy) | 22 |
| **Total** | **2,114** |

**C2. Primary cohort and outcome by trial** (Table 1 of the report)

| Trial | Age 18 or over | Censored before day 730 | Primary cohort | Event by day 730 | No event | Event rate |
|---|---|---|---|---|---|---|
| AAML03P1 | 4 | 3 | 93 | 46 | 47 | 49.5% |
| AAML0531 | 45 | 17 | 714 | 341 | 373 | 47.8% |
| AAML1031 | 87 | 46 | 945 | 507 | 438 | 53.7% |
| CCG2961 | 1 | 0 | 66 | 50 | 16 | 75.8% |
| **Total** | **137** | **66** | **1,818** | **944** | **874** | **51.9%** |

**C2b. Analysis data set (1,884) by group**

| Group | Children | Event by day 730 | No event | Follow-up (days) |
|---|---|---|---|---|
| Primary cohort | 1,818 | 944 | 874 | 1 to 4,037 |
| Censored early (sensitivity only) | 66 | 0 | 66 (assumed) | 0 to 723 |
| **Total** | **1,884** | **944** | **940** | |

**C3. Events within 730 days are never excluded for short follow-up** (check passed:
no "Censored before day 730" row)

| Step | Records with an event by day 730 |
|---|---|
| Included | 944 |
| Age 18 or over | 63 |
| Duplicate record (TARGET-21 copy) | 18 |
| APL (AAML0631) | 8 |

**C4. Missing values in the primary cohort (1,818 children)**

| Variable | Missing |
|---|---|
| Age, sex, WBC | 0 |
| Race (unknown) | 151 |
| Ethnicity (unknown) | 59 |
| Marrow blast % | 125 (6.9%) |
| FLT3-ITD | 2 |
| NPM1 | 14 |
| CEBPA | 10 |
| t(8;21) | 56 |
| inv(16) | 55 |

**C5. Age rounding:** TARGET-20-PANDIX is 6,573 days old (17.996 years, shown as 18.00).
It is under 18, so age is filtered on `age_days`, not the rounded `age_years`.
