# Data update schedule

Updates to the Bren Student Data Explorer have historically (2022 - 2024) occurred at slightly different times throughout the year, largely because career placement and admissions data are available at different times. **Ideally, we keep a consistent update schedule.** Beginning Spring 2025, I (Sam) and proposing that we make updates on the following timeline:

**April / May**
- Add updated career placement data for the prior year (e.g. we add career placement data for the Class of 2024 in Spring 2025)
- Add admissions data for the upcoming year (e.g. we add admissions data for the incoming Class of 2025 in Spring 2025)

**October / November**
- Update admissions data based on last-minute changes to admits (i.e. it is not unusual to have some amount of "melt" e.g. admits who SIRed "Yes" but ultimately don't show up for the start of the program, decide to leave during the the first few weeks of the program, defer until the following year, etc.). We want to account for these students so that the dashboard data reflects our programs' number of enrolled students as accurately as possible.

# Getting raw data

The following contacts should add raw data to the shared Bren Dashboard Google Drive. Sam Shanny-Csik (scsik@ucsb.edu) or Jamie Montgomery (jmontgomery@bren.ucsb.edu) can provide access to Drive as needed:

| Name            | Department                   | Contact                | # of files requested                                            | Google Drive folder (for raw data)                                                                                                                                                                                                                    | File naming structure                                                                                              |
|-----------------|------------------------------|------------------------|-----------------------------------------------------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|--------------------------------------------------------------------------------------------------------------------|
| Kristine Duarte | Admissions / Student Affairs | kristine@bren.ucsb.edu | 1 (includes all application / admissions data for a given year) | Add raw data to [`admissions/raw-data`](https://drive.google.com/drive/u/0/folders/116nwRhFXo7DCjNjQMe2ICMnJXnF8SWOA)                                                                                                                                 | `application-export-YYYY` (e.g. `application-export-2025`)                                                         |
| Kimberly Yom    | Admissions / Student Affairs | kyom@bren.ucsb.edu     | 1 per program cohort (MEDS / MESM), as necessary                | Add spreadsheet with student *melt* (those that SIR yes but end up not attending or dropping from the program) to [`admissions/raw-data`](https://drive.google.com/drive/u/0/folders/116nwRhFXo7DCjNjQMe2ICMnJXnF8SWOA)                               | `programAcronym YYYY Dropped Application IDs.csv` (e.g. `MESM 2026 Dropped Application IDs.csv`)                   |
| Miya Scheble    | Career Services              | miya@bren.ucsb.edu     | 2 per program cohort (MEDS / MESM); 4 total                     | Add raw data to [`career/raw-data/`](https://drive.google.com/drive/u/0/folders/1IVix2exiOE81QjVA043qR-NCz3Q1hnoJ); create a new year folder (e.g. `2024/`) inside the `MESM/` and `MEDS/` subdirectories, and add raw data to the respective folders | (varies a bit year to year) `programAcronym YYYY_Active Placement....`, `programAcronym YYYY Initial Placement...` |
