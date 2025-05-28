# A. Data source descriptions

## Career Outcomes data

Bren graduates (MEDS & MESM only) are prompted to fill out a job placement survey (hereafter referred to as the **"Career Exit Survey"**) between graduation (June) and ~6 months post-graduation (January). The Career Exit Survey requests a report on their current job status and  details about their first post-grad position (if applicable). Surveys are distributed by the Bren Career Team via email, and graduates are reminded to complete it in the months following graduation. Not all graduates complete the survey (it's not mandatory), and those that do are not obligated to report all requested details. The number of **survey respondents** (almost) always is less than the number of **graduates.** The results of this Career Exit Survey feed the **Career Outcomes** tab of the Bren Student Data Explorer.

There are **four** data sets (two for MEDS, two for MESM) that are generated from this survey, pre-processed / cleaned and used throughout the dashboard:

- **initial career placement (also referred to as "placement" or "initial placement"):** includes details about first *job position* taken upon completion of a Bren graduate degree program; only includes data for individuals who reported accepting a job offer, but not those who are still searching for a job, are taking time off before searching for a job, or are pursing an additional advanced degree; MEDS & MESM alumni are represented in separate data sets
- **active career placement (also referred to as "active placement" or "status"):** includes name, year, and job status; includes individuals who report taking time off from the job search, those who are actively searching (but have not accepted an offer yet), and those who are pursing an advanced degree, and those who accepted a job; MEDS & MESM alumni are represented in separate data sets

Note: Career placement data is the result of the Career Service team's efforts to collect initial job placement data from the time students are in the MEDS program (first job placements typically occur ~spring quarter), through January the following year. Admissions and associated demographics data are pulled from UCSB's application data base. < MOVE THIS SOMEWHERE ELSE

## Admissions / Demographics data 

All data represented in the **Demographics** tab are drawn from Bren application/admissions/enrollment data, which are provided by **UCSB Graduate Division**.

- SIR = Statement of Intent to Register
- "melt" = applicants who SIR yes and who reverse their decision, fail to register for classes / attend, drop out of their program after attending for some period of time

# B. Dashboard values / viz

## i. Career Outcomes tab

### Green career tab valueBox 

***(uses `meds_status` & `mesm_status` data frames; see `bren-student-data-exploter/r/employmentStatus_stat_valueBox.R`)***

![Screenshot 2025-05-16 at 10 13 35 AM](https://github.com/user-attachments/assets/35303e16-2197-40bd-85be-db37e322ee36)

Alumni may report their post-graduation status (see `member_status` variable; e.g. secured a position, actively searching, or taking time off) in the Career Exit Survey. For the purposes of calculating the placement rate, only graduates who were actively seeking employment are included. The placement percentage is calculated as follows:

`Placement Rate (%) = (Number of graduates placed in a job) / (Total number of active job seekers who completed the survey)`

Alumni who indicate they are “taking time off from the job search” are excluded from the total number of survey respondents used in this calculation.

### Light blue career tab valueBox

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-exploter/r/initPlacementSatisfaction_stat_valueBox.R`)***
 
![Screenshot 2025-05-16 at 10 13 47 AM](https://github.com/user-attachments/assets/f539f35d-cdb6-4fa3-82c6-a879da6492ed)

Alumni who report having accepted a job in the Career Exit Survey also may indicate job satisfaction (see `placement_satisfaction` variable). The satisfaction percentage is calculated as follows:

`Satisfaction Rate (%) = (Number of placed graduates who select being "satisfied" or "very satisfied" with their initial job placement) / (Total number of placed graduates)`

### Dark blue career tab valueBox

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-exploter/r/brenNet_stat_valueBox.R`)***

![Screenshot 2025-05-16 at 10 13 41 AM](https://github.com/user-attachments/assets/43219d85-02ca-4a18-b7f7-595d9cb4a36b)

Alumni who report having accepted a job in the Career Exit Survey also may indicate how they found that position (see the `job_source` variable). The job source percentage is calculated as:

**Job Source (%) = (Number of placed graduates who selected either "Bren School Network" or "Personal/Professional Contacts") / (Total number of placed graduates)**

Originally, only alumni who selected "Bren School Network" were included in this calculation. However, we believe this approach underrepresents the impact of the Bren Career Team’s services. While "Bren School Network" often refers to placements via Bren Connect or other school-sponsored events, the Career Team also plays a key role in preparing students to effectively network and build meaningful professional relationships. Including "Personal/Professional Contacts" better reflects the broader value of the training and support provided by the Career Team.

### Initial Employers and Sectors + Job Titles tables

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-exploter/r/initialEmployers_table.R` & `initialTitle_table.R`)***

<img src="https://github.com/user-attachments/assets/22c99d2d-dfaa-4e41-aded-f641ac5cadc6" width="500">
<img src="https://github.com/user-attachments/assets/db1d53d7-1d61-40b9-9ae5-3f47bc789411" width="500">

Alumni who report having accepted a job in the Career Exit Survey also may indicate the employer's name (see `employer_account_name` variable) and sector (see `employer_sector` variable). These are grouped by employer, counted, and listed in the Initial Employers and Sectors table. Graduates also report their position title (see `job_title` variable), which are separately grouped by title, counted, and represented in the Job Titles table. Job titles are separated from employers to protect alumni confidentiality. 

### Domestic Placement map

***(uses `meds_dom_placement_data` & `mesm_dom_placement_data` data frames; see `bren-student-data-exploter/r/domesticPlacement_map.R`)***

<img src="https://github.com/user-attachments/assets/7ac14a97-145d-40af-87b1-f7eb267009a8" width="500">

Alumni who report having accepted a US-based job in the Career Exit Survey may also indicate the U.S. state where their employer is located (see the `work_location_state` variable in the `*_placement` data frames). These state responses are grouped, counted, and visualized on a map. States with more working alumni are shown in darker green. Users can hover over a state to see a tooltip displaying the state name and the number of alumni employed there.

### International Placement table

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-exploter/r/internationalPlacement_table.R`)***

<img src="https://github.com/user-attachments/assets/872011a3-4376-4067-b388-5a88095ebc98" width="500">

Alumni who report having accepted an international job in the Career Exit Survey may also indicate the country where their employer is located (see the `work_location_country` variable). These country responses are grouped, counted, and listed in the International Placement table.

### Geographic Comparison plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-exploter/r/geographicComparison_table.R`)***

<img src="https://github.com/user-attachments/assets/3da31773-e5ad-4719-936f-1a715b2021b8" width="500">

This plot shows counts of alumni who accepted US-based (domestic, within CA & out of state) or international-based positions, by year (see the `location` variable). 

### Salary plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-explorer/r/salary_plot.R`)***

### Salary by Sector plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-explorer/r/salaryBySector_plot.R`)***

### Salary by Specialization plot

***(uses `mesm_placement` data frame ONLY (no MEDS specializations); see `bren-student-data-explorer/r/salarySpecialization_plot.R`)***

### Placement Status plot

***(uses `meds_status` & `mesm_status` data frames; see `bren-student-data-explorer/r/placementStatus_plot.R`)***

### Sector Trends plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-explorer/r/sectorTrends.R`)***

### Sector Satisfaction plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-explorer/r/sectorSatisfaction.R`)***

### Job Source plot

***(uses `meds_placement` & `mesm_placement` data frames; see `bren-student-data-explorer/r/jobSource_plot.R`)***

## ii. Demographics tab