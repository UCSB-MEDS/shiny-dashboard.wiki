- update `curr_year` to match the most recent year for which we have career placement data
- add `data/` folder to `bren-student-data-explorer/`


Raw (pre-processed) career placement data still need to be cleaned. Some examples include:

- ensure all initial job placement location names are consistent (e.g. USA vs US vs United States)
- fixing oddly formatted location names
- add missing state when city is available (or vice versa)
- ensuring no redundant alumni (in case they filled out the career survey more than once when they accepted a new position)
- etc.

**IMPORTANT:** Currently, all data cleaning takes place in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard), which also contains the dashboard code. The cleaning scripts can be found in the [`data-cleaning/` directory](https://github.com/UCSB-MEDS/shiny-dashboard/tree/main/data-cleaning). While it might be more organizationally appropriate to store these scripts in the [`career-data `repository](https://github.com/UCSB-MEDS/career-data), keeping them alongside the app code is more practical. Each year, the cleaning pipeline requires updates to accommodate new data, and these needs often become apparent when running the app with the latest data. Having the cleaning scripts and the app in the same repository makes it easier to test the app, revise the cleaning pipeline code, and regenerate the .rds files that the app calls in `global.R`.

# 1. Save copies of pre-processed data to `shiny-dashboard` repository

1. Locate the pre-processed data files in your local `career-data` repository (**NOTE:** the `data/` directory of the `career-data` repo is in the `.gitignore` so that data aren't accidentally pushed to GitHub -- the repo is *private*, so this is an added precaution). You should have **four** files:
- `meds_placement_YYYY_YYYY.rds`
- `mesm_placement_YYYY_YYYY.rds`
- `meds_status_YYYY_YYYY.rds`
- `mesm_status_YYYY_YYYY.rds`

2. Copy all four pre-processed data files into the `bren-student-data-explorer/data/` directory of your local `shiny-dashboard` repository.

3. Delete (or temporarily move into an `bren-student-data-explorer/data/OLD/` directory) any old pre-processed data files.

# 2. Clean initial placement data

There are two initial placement data cleaning scripts that live in the `data-cleaning/` directory of the `shiny-dashboard` repository: 

- `meds-placement-cleaning.qmd` (for cleaning `meds_placement_YYYY_YYYY.rds`)
- `mesm-placement-cleaning.qmd` (for cleaning `mesm_placement_YYYY_YYYY.rds`)

Follow these same steps for each of the above files.

1. In section 0, update the file name within `readRDS()` to match the new pre-processed data file name (this should only mean changing the year range suffix of the file name).

2. Run the existing data cleaning pipeline in section 1. 

3. Inspect the resulting data frame. **Newly added data almost always necessitate additional data cleaning -- update the cleaning pipeline in section 1 accordingly.**

4. Run section 2 to write cleaned data to file with the name `*_placement_cleaned.rds`. This code should save this file to the repo's `bren-student-data-explorer/data/` directory.

---

***NOTE:** Active placement (status) data (which are pre-processed in the [`career-data` repo](https://github.com/UCSB-MEDS/career-data) and saved as `mesm_status_YYYY_YYYY.rds` & `meds_status_YYYY_YYYY.rds`) do not require additional cleaning.*


