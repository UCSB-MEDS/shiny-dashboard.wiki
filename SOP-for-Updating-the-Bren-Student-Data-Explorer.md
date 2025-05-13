Carefully review and follow this Standard Operating Procedure when making updates to the Bren Student Data Explorer. Contact Sam Shanny-Csik (scsik@ucsb.edu) with any questions.

# 1. Setup

1. Get access to the [Bren Dashboard](https://drive.google.com/drive/u/0/folders/0AEvUaJr6qqFLUk9PVA) Shared Google Drive (Sam Shanny-Csik or Jamie Montgomery can provide access)
2. Get added as a collaborator to the [UCSB-MEDS](https://github.com/UCSB-MEDS) GitHub Organization and **clone** the following repos (Sam Shanny-Csik or Jamie Montgomery can add collaborators):

- [`shiny-dashboard`](https://github.com/UCSB-MEDS/shiny-dashboard) (public)
- [`career-data`](https://github.com/UCSB-MEDS/career-data) *(private)*
- [`admissions-data`](https://github.com/UCSB-MEDS/admissions-data) *(private)*

3. Work on branches when updating any of the repositories. In the terminal, run the following lines, one-by-one, to create a new branch. One complete, you can edit files and add / commit / push as normal.

```
# create a new local branch (e.g. csik-spring25-career-updates)
git checkout -b name-of-branch

# push local branch to GitHub
git push -u origin name-of-branch
```

# 2. Get new raw data

Follow the steps outlined in the [Getting new (updated) data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Getting-new-(updated)-data) wiki.

# 3. Pre-process raw data

Follow the steps outlined in the [Pre-process raw career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Pre%E2%80%90process-raw-career-placement-data) wiki.

# 4. Clean career placement data

Follow the steps outlined in the [Clean career placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-career-placement-data) wiki.

# 5. Clean domestic job placement data

Follow the steps outline in the [Clean domestic job placement data](https://github.com/UCSB-MEDS/shiny-dashboard/wiki/Clean-domestic-job-placement-data) wiki.

# tbd

- merge branches into `main`
- contact Kat Le for deployment on Bren Servers

---

*(This is a modified / updated version of the [original SOP](https://docs.google.com/document/d/1ibdTt1KVG3TjUAJ8tIk567bg8sinbVG8KbMmRmD0UHI/edit?tab=t.0) in Google Drive)*