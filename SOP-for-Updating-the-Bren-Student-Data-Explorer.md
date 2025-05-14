Carefully review and follow this Standard Operating Procedure when making updates to the Bren Student Data Explorer. Contact Sam Shanny-Csik (scsik@ucsb.edu) with any questions.

# 1. Setup

Follow the steps outlined in the [Setup](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Setup) wiki.

# 2. Get new raw data

Follow the steps outlined in the [Getting new (updated) data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Getting-new-(updated)-data) wiki.

# 3. Pre-process raw data

## 3a. Pre-process raw career placement data

Follow the steps outlined in the [Pre-process raw career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Pre%E2%80%90process-raw-career-placement-data) wiki.

## 3b. Pre-process raw admissions data

*coming soon*

- use `admissions-data` repo

# 4. Copy pre-processed data to [shiny-dashboard](https://github.com/UCSB-MEDS/shiny-dashboard) repo

*coming soon*

# 5. Clean data

## 5a. Clean career data

Clean career placement data following the steps outlined in the [Clean career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-career-placement-data) wiki.

## 5b. Clean admissions data 

*coming soon*

- update file name `apps <- readRDS(here::here("raw-data", "apps_2017_2024.rds"))`
- add new section for assigning `admission_year`
- update `curr_year`

## 5c. Clean domestic job placement data

Follow the steps outline in the [Clean domestic job placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-domestic-job-placement-data) wiki.

# tbd. Update the dashboard's career data

Follow the steps outlined in the [Update the dashboard's career data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Update-the-dashboard's-career-data) wiki.

# tbd. Update dashboard text elements

# tbd

- merge branches into `main`
- contact Kat Le for deployment on Bren Servers

---

*(This is a modified / updated version of the [original SOP](https://docs.google.com/document/d/1ibdTt1KVG3TjUAJ8tIk567bg8sinbVG8KbMmRmD0UHI/edit?tab=t.0) in Google Drive)*