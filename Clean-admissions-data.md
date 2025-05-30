Like career placement data, admissions data must also be cleaned before it can be used by the dashboard. In addition to this cleaning, a number of differently-wrangled data frames must be produced and saved in order to build the various dashboard visuals. Be sure to explore all variables for inconsistencies (though these admissions data should *not* change as much year-to-year as career placement data). Follow the steps below:

- [ ] 1. Locate the `application-cleaning.qmd` script inside the [`shiny-dashboard/data-cleaning/` directory](https://github.com/UCSB-MEDS/shiny-dashboard/tree/main/data-cleaning)
- [ ] 2. In section 0, update the file name that's being read in and saved to the object, `app`, to match the new pre-processed data file name (this should only mean changing the year range suffix of the file name):

```
apps <- readRDS(here::here("raw-data", "apps_2017_20XX.rds"))
```

- [ ] 3. We account for student "melt" by filtering out those applicants by their `application_id`. *If available*, create new vectors (with the naming scheme, `me**20YY`) containing these `application_id`s in section 0. 

***Important:** While application data is typically available after the April 15th SIR deadline, data on student melt will not be finalized until the Fall quarter is underway. If you’re updating admissions data in the Spring, you’ll need to revisit and update the admissions cleaning pipeline once this new data becomes available. For access to spreadsheets containing student names and application IDs, please contact Kimberly Yom (kyom@bren.ucsb.edu). Save these spreadsheets in the Bren Dashboard Google Drive under
[data/admissions/raw-data/dropped-applications](https://drive.google.com/drive/u/0/folders/1i9HTRJ88qNSWNlr4KEAXLZ7n6rEKjWEz).*

- [ ] 4. admission_year in section 1
- [ ] 5. Run sections 2 - 7, which wrangle a number of data frames which are used throughout the dashboard. *You should not need to make any large updates to the wrangling pipelines in these sections, but always inspect the resulting data frames to ensure they look appropriate.*
- [ ] 6. Run section 8 to write the following data frames to file. All files will be saved to the `shiny-dashboard/bren-student-data-explorer/data/` directory:
- `enrolled`
- `admissions`
- `ug_geoms`
- `ipeds`
- `diversity_stats`



