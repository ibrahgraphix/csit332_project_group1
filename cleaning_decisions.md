# Component A, Week 3: cleaning decisions

Group 1 (CSIT332). Members: Ibrahim Shelukindo, Abhinav N, Nakul Shyamkumar.

## Rules that apply to every dataset

- **Output shape.** One file per dataset: columns `f1, f2, ... fk` and `y`. Numbers only, no missing values, no text, no ID columns.
- **Which class is 1.** `y = 1` is the minority class, so "prevalence" is always the share of 1s.
- **Order of work.** The frozen split is made first. Every later step is then fitted on the **study pool only** and applied to all rows: the 30% missing-value rule, the median used to fill gaps, which columns are constant, and the mean and standard deviation used for standardising (population sd, ddof = 0). Nothing is learned from the test rows.
- **Missing values.** A column with more than 30% missing in the study pool is dropped. Remaining gaps in number columns are filled with the pool median. A missing value in a category column becomes its own level. Where a dataset needed different handling, its section says so.
- **Categorical columns.** One-hot encoding, first level dropped. A category column with more than 20 levels is dropped (rule applied only where it matters; each section lists it).
- **The split.** 30% frozen test set, stratified on `y`, seed **332** (`train_test_split(test_size=0.30, stratify=y, random_state=332, shuffle=True)`). The split file has `row_index` (position in the prepared file, from 0, after any rows were dropped) and `split` (`pool` or `test`).
- **Smallest feasible sample.** Component B skips a sample with fewer than 5 positive cases. For each dataset we give the smallest of 50, 100, 200, 500, 1000, 2000 where sample size x pool prevalence is at least 5.
- **Not uploaded.** The scripts download the data. The prepared files are not part of the submission.

## 1. Adult (Census Income): `prepare_adult.py`

- **Source.** https://raw.githubusercontent.com/jbrownlee/Datasets/master/adult-all.csv
- **Target.** income '>50K' = 1, '<=50K' = 0 (already binary).
- **Missing values.** missing values in workclass (2,799), occupation (2,809), native_country (857).
  - Rows dropped: **3,620**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** 7 column(s) (workclass, marital_status, occupation, relationship, race, sex, native_country) became **75 new columns**.
- **Columns dropped (and why).** `education`: same information as education_num (a text version of the same number); `fnlwgt`: survey sampling weight, not a property of the person.
- **Constant in the pool (dropped).** none.
- **Final.** 45,222 rows, 80 features, prevalence 24.78% (11,208 ones, 34,014 zeros). Pool 31,655 rows at 24.79%, test 13,567 rows at 24.78%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 12.4 / 24.8 / 49.6 / 123.9 / 247.9 / 495.7.

## 2. Bank Marketing: `prepare_bank_marketing.py`

- **Source.** https://raw.githubusercontent.com/khatrideepti/Bank-Marketing-Data-Analysis/master/bank-full.csv
- **Target.** y 'yes' = 1, 'no' = 0 (already binary).
- **Missing values.** the word `unknown` was kept as its own category in job (288), education (1,857), contact (13,020), poutcome (36,959).
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** 9 column(s) (job, marital, education, default, housing, loan, contact, month, poutcome) became **35 new columns**.
- **Columns dropped (and why).** `duration`: call length is only known after the call, so it cannot be used to predict the outcome (the UCI notes say to drop it for a realistic model).
- **Constant in the pool (dropped).** none.
- **Final.** 45,211 rows, 41 features, prevalence 11.70% (5,289 ones, 39,922 zeros). Pool 31,647 rows at 11.70%, test 13,564 rows at 11.70%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 5.8 / 11.7 / 23.4 / 58.5 / 117.0 / 234.0.

## 3. Online Shoppers Purchasing Intention: `prepare_online_shoppers.py`

- **Source.** https://raw.githubusercontent.com/sharmaroshan/Online-Shoppers-Purchasing-Intention/master/online_shoppers_intention.csv
- **Target.** Revenue True = 1, False = 0 (already binary).
- **Missing values.** 0 empty cells.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** 2 column(s) (Month, VisitorType) became **11 new columns**.
  - Changed from True/False to 1/0: Weekend.
  - Kept as numbers although they are codes: OperatingSystems, Browser, Region, TrafficType.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 12,330 rows, 26 features, prevalence 15.47% (1,908 ones, 10,422 zeros). Pool 8,631 rows at 15.48%, test 3,699 rows at 15.46%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 7.7 / 15.5 / 31.0 / 77.4 / 154.8 / 309.6.

## 4. Default of Credit Card Clients: `prepare_credit_default.py`

- **Source.** https://raw.githubusercontent.com/YuChenAmberLu/Data-Science--Credit-Card-Default/master/UCI_Credit_Card.csv
- **Target.** default.payment.next.month: 1 = default, 0 = no default (already binary).
- **Missing values.** 0 empty cells.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** 3 column(s) (SEX, EDUCATION, MARRIAGE) became **10 new columns**.
- **Columns dropped (and why).** `ID`: row identifier.
- **Constant in the pool (dropped).** none.
- **Final.** 30,000 rows, 30 features, prevalence 22.12% (6,636 ones, 23,364 zeros). Pool 21,000 rows at 22.12%, test 9,000 rows at 22.12%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 11.1 / 22.1 / 44.2 / 110.6 / 221.2 / 442.4.

## 5. MAGIC Gamma Telescope: `prepare_magic_gamma.py`

- **Source.** https://raw.githubusercontent.com/EpistasisLab/tpot/master/tutorials/MAGIC%20Gamma%20Telescope/MAGIC%20Gamma%20Telescope%20Data.csv
- **Target.** Class 'h' (hadron) = 1, 'g' (gamma) = 0 (already binary; hadron is the minority class).
- **Missing values.** 0 empty cells.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** none.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 19,020 rows, 10 features, prevalence 35.16% (6,688 ones, 12,332 zeros). Pool 13,314 rows at 35.17%, test 5,706 rows at 35.16%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 17.6 / 35.2 / 70.3 / 175.8 / 351.7 / 703.3.

## 6. Porto Seguro Safe Driver: `prepare_porto_seguro.py`

- **Source.** OpenML 42206 (https://www.openml.org/d/42206)
- **Target.** original label '1' -> 1 (minority, 21694 rows); original label '0' -> 0.
- **Missing values.** none found.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: ps_car_03_cat (69.1%), ps_car_05_cat (44.8%).
  - Number cells filled with the pool median: 150,398 cells in 4 columns.
  - Category cells that were missing and became their own level: ps_ind_02_cat (216), ps_ind_04_cat (83), ps_ind_05_cat (5,809), ps_car_01_cat (107), ps_car_02_cat (5), ps_car_07_cat (11,489), ps_car_09_cat (569).
- **Categorical columns.** 11 column(s) (ps_ind_02_cat, ps_ind_04_cat, ps_ind_05_cat, ps_car_01_cat, ps_car_02_cat, ps_car_04_cat, ps_car_06_cat, ps_car_07_cat, ps_car_08_cat, ps_car_09_cat, ps_car_10_cat) became **63 new columns**.
  - Dropped for having more than 20 levels: ps_car_11_cat (104).
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 595,212 rows, 86 features, prevalence 3.64% (21,694 ones, 573,518 zeros). Pool 416,648 rows at 3.64%, test 178,564 rows at 3.64%. Seed 332.
- **Smallest feasible sample size: 200.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 1.8 / 3.6 / 7.3 / 18.2 / 36.4 / 72.9.

## 7. APS Failure (Scania): `prepare_aps_failure.py`

- **Source.** OpenML 41138 (https://www.openml.org/d/41138)
- **Target.** original label 'pos' -> 1 (minority, 1375 rows); original label 'neg' -> 0.
- **Missing values.** none found.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: ab_000 (77.2%), bk_000 (38.2%), bl_000 (45.3%), bm_000 (65.9%), bn_000 (73.3%), bo_000 (77.2%), bp_000 (79.5%), bq_000 (81.2%), br_000 (82.1%), cr_000 (77.2%).
  - Number cells filled with the pool median: 548,597 cells in 159 columns.
- **Categorical columns.** none.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** cd_000.
- **Final.** 76,000 rows, 159 features, prevalence 1.81% (1,375 ones, 74,625 zeros). Pool 53,200 rows at 1.81%, test 22,800 rows at 1.81%. Seed 332.
- **Smallest feasible sample size: 500.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 0.9 / 1.8 / 3.6 / 9.0 / 18.1 / 36.2.

## 8. MiniBooNE: `prepare_miniboone.py`

- **Source.** OpenML 41150 (https://www.openml.org/d/41150)
- **Target.** original label 'True' -> 1 (minority, 36499 rows); original label 'False' -> 0.
- **Missing values.** -999 means 'not measured', so these values were made missing: ParticleID_0 (468), ParticleID_1 (468), ParticleID_2 (468), ParticleID_3 (468), ParticleID_4 (468), ParticleID_5 (468), ParticleID_6 (468), ParticleID_7 (468), ParticleID_8 (468), ParticleID_9 (468), ParticleID_10 (468), ParticleID_11 (468), ParticleID_12 (468), ParticleID_13 (468), ParticleID_14 (468), ParticleID_15 (468), ParticleID_16 (468), ParticleID_17 (468), ParticleID_18 (468), ParticleID_19 (468), ParticleID_20 (468), ParticleID_21 (468), ParticleID_22 (468), ParticleID_23 (468), ParticleID_24 (468), ParticleID_25 (468), ParticleID_26 (468), ParticleID_27 (468), ParticleID_28 (468), ParticleID_29 (468), ParticleID_30 (468), ParticleID_31 (468), ParticleID_32 (468), ParticleID_33 (468), ParticleID_34 (468), ParticleID_35 (468), ParticleID_36 (468), ParticleID_37 (468), ParticleID_38 (468), ParticleID_39 (468), ParticleID_40 (468), ParticleID_41 (468), ParticleID_42 (468), ParticleID_43 (468), ParticleID_44 (468), ParticleID_45 (468), ParticleID_46 (468), ParticleID_47 (468), ParticleID_48 (468), ParticleID_49 (468).
  - Rows dropped: **468** (every feature missing (-999)).
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** none.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 129,596 rows, 50 features, prevalence 28.16% (36,488 ones, 93,108 zeros). Pool 90,717 rows at 28.16%, test 38,879 rows at 28.15%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 14.1 / 28.2 / 56.3 / 140.8 / 281.6 / 563.1.

## 9. Nomao: `prepare_nomao.py`

- **Source.** OpenML 1486 (https://www.openml.org/d/1486)
- **Target.** original label '1' -> 1 (minority, 9844 rows); original label '2' -> 0.
- **Missing values.** none found.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: none.
- **Categorical columns.** 29 column(s) (V7, V8, V15, V16, V23, V24, V31, V32, V39, V40, V47, V48, V55, V56, V63, V64, V71, V72, V79, V80, V87, V88, V92, V96, V100, V104, V108, V112, V116) became **56 new columns**.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 34,465 rows, 145 features, prevalence 28.56% (9,844 ones, 24,621 zeros). Pool 24,125 rows at 28.56%, test 10,340 rows at 28.56%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 14.3 / 28.6 / 57.1 / 142.8 / 285.6 / 571.3.

## 10. Higgs: `prepare_higgs.py`

- **Source.** OpenML 23512 (https://www.openml.org/d/23512)
- **Target.** original label '0' -> 1 (minority, 46223 rows); original label '1' -> 0.
- **Missing values.** 9 empty cells.
  - Rows dropped: **0**.
  - Columns dropped for more than 30% missing in the pool: none.
  - Number cells filled with the pool median: 9 cells in 9 columns.
- **Categorical columns.** none.
- **Columns dropped (and why).** none.
- **Constant in the pool (dropped).** none.
- **Final.** 98,050 rows, 28 features, prevalence 47.14% (46,223 ones, 51,827 zeros). Pool 68,635 rows at 47.14%, test 29,415 rows at 47.14%. Seed 332.
- **Smallest feasible sample size: 50.** Expected positives at 50 / 100 / 200 / 500 / 1000 / 2000 rows: 23.6 / 47.1 / 94.3 / 235.7 / 471.4 / 942.8.

