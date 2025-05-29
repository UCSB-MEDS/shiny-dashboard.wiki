Carefully review and follow this Standard Operating Procedure when making updates to the Bren Student Data Explorer. Detailed instructions live in separate wiki pages and are are hyperlinked, below. Contact Sam Shanny-Csik (scsik@ucsb.edu) with any questions.

1. **[Setup](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Setup)** *(gain access to data & repositories, create branches)*
2. **[Request & save new (updated) raw data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Request-&-save-new-(updated)-raw-data)** *(occurs in [Bren Dashboard Google Drive](https://drive.google.com/drive/u/0/folders/0AEvUaJr6qqFLUk9PVA))*
3. **[Pre-process raw career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Pre%E2%80%90process-raw-career-placement-data)** *(occurs in the [`career-data` repo](https://github.com/UCSB-MEDS/career-data))*
4. **[Pre-process raw admissions data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Pre%E2%80%90process-raw-admissions-data)** *(occurs in the [`admissions-data` repo](https://github.com/UCSB-MEDS/admissions-data))*
4. **[Copy pre-processed data into the dashboard repository](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Copy-pre%E2%80%90processed-data-into-the-dashboard-repository)** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
5. **[Clean career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-career-placement-data)** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
6. **[Get geometries](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Get-geometries)** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
7. **[Clean domestic job placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-domestic-job-placement-data)** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
8. **[Clean admissions data]** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
9. **Update `global.R`** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
10. **Merge branch into `main`** *(occurs in the [`shiny-dashboard` repository](https://github.com/UCSB-MEDS/shiny-dashboard))*
11. **Test deployment**
12. **Deploy the dashboard at https://shinyapps.bren.ucsb.edu/student-data-explorer/**




---

## 5b. Clean admissions data 

*coming soon*

- update file name `apps <- readRDS(here::here("raw-data", "apps_2017_2024.rds"))`
- add new section for assigning `admission_year`
- update `curr_year`

## 5c. Clean domestic job placement data

Follow the steps outline in the [Clean domestic job placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-domestic-job-placement-data) wiki.

# tbd. Update the dashboard's career data

Follow the steps outlined in the [Update the dashboard's career data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Update-the-dashboard's-career-data) wiki.



- merge branches into `main`
- contact Kat Le for deployment on Bren Servers

---

*(This is a modified / updated version of the [original SOP](https://docs.google.com/document/d/1ibdTt1KVG3TjUAJ8tIk567bg8sinbVG8KbMmRmD0UHI/edit?tab=t.0) in Google Drive)*