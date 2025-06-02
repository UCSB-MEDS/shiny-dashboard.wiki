All dashboard elements are constructed as functions, which live in their own individual scripts inside `bren-student-data-explorer/r`. Find information about each of these elements, below:

# A. Inputs

## i. year radio buttons

Radio buttons appear throughout the **Career Outcomes** tab, allowing users to select All Years or a single specific year of career outcomes data to visualize. Code to produce this widget can be found in the `year_radioButtons.R` script.

<img src="https://github.com/user-attachments/assets/b3e3dae3-3ae7-4d82-af10-c78fb8ad98cc" width="200">

## ii. program radio buttons

Radio buttons appear throughout the **Demographics** tab, allowing users to select which Bren program to visualize data for. Code to produce this widget can be found in the `program_radioButtons.R` script.

<img src="https://github.com/user-attachments/assets/01c41f8b-5f2c-47a3-8b8d-bb7662b4814f" width="200">

# B. Outputs

## i. Green career tab valueBox

Alumni may report their post-graduation status (see `member_status variable`; e.g. secured a position, actively searching, or taking time off) in the Career Exit Survey. For the purposes of calculating the placement rate, only graduates who were actively seeking employment are included (i.e. alumni who indicate they are “taking time off from the job search” are excluded from the total number of survey respondents). The placement percentage is calculated as follows:

```
Placement Rate (%) = (Number of graduates placed in a job) / (Total number of active job seekers who completed the survey)
```

Code to produce this widget can be found in the `employmentStatus_stat_valueBox.R` script and uses the `meds_status` & `mesm_status` data frames.

<img src="https://github.com/user-attachments/assets/03867e8a-459d-4121-9ad5-c708cc5c46a6" width="200">

## ii. Light blue career tab valueBox

Alumni who report having accepted a job in the Career Exit Survey also may indicate job satisfaction (see `placement_satisfaction` variable). The satisfaction percentage is calculated as follows:

```
Satisfaction Rate (%) = (Number of placed graduates who select being "satisfied" or "very satisfied" with their initial job placement) / (Total number of placed graduates)
```

Code to produce this widget can be found in the `initPlacementSatisfaction_stat_valueBox.R` script and uses the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/29e1c205-ee24-440c-9927-82741961e166" width="200">

## iii. Dark blue career tab valueBox

Alumni who report having accepted a job in the Career Exit Survey also may indicate how they found that position (see the `job_source` variable). The job source percentage is calculated as:

```
Job Source (%) = (Number of placed graduates who selected either "Bren School Network" or "Personal/Professional Contacts") / (Total number of placed graduates)
```

Originally, only alumni who selected "Bren School Network" were included in this calculation. However, we believe this approach underrepresents the impact of the Bren Career Team’s services. While "Bren School Network" often refers to placements via Bren Connect or other school-sponsored events, the Career Team also plays a key role in preparing students to effectively network and build meaningful professional relationships. Including "Personal/Professional Contacts" better reflects the broader value of the training and support provided by the Career Team.

Code to produce this widget can be found in the `brenNet_stat_valueBox.R` script and uses the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/9dc4c804-76a1-4328-93c4-65b856e5ae86" width="400">

## iv. Initial Employers and Sectors + Job Titles tables

Alumni who report having accepted a job in the Career Exit Survey also may indicate the employer's name (see `employer_account_name` variable) and sector (see `employer_sector` variable). These are grouped by employer, counted, and listed in the Initial Employers and Sectors table. Graduates also report their position title (see `job_title` variable), which are separately grouped by title, counted, and represented in the Job Titles table. Job titles are separated from employers to protect alumni confidentiality.

Code to produce this widget can be found in the `initalEmployers_table.R` & `initialTitle_table.R` scripts and use the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/028b3126-ed87-4759-a667-28f83d65d9a3" width="400">
<img src="https://github.com/user-attachments/assets/bb32f882-c492-4552-9b1f-fa2b0c783fa5" width="400">

## v. Domestic Placement map

Alumni who report having accepted a US-based job in the Career Exit Survey may also indicate the U.S. state where their employer is located (see the `work_location_state` variable). These state responses are grouped, counted, and visualized on a map. States with more working alumni are shown in darker green. Users can hover over a state to see a tooltip displaying the state name and the number of alumni employed there.

Code to produce this widget can be found in the `domesticPlacement_map.R` script and uses the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/4371919a-a3b5-4a3c-861e-dc7ffcceef69" width="400">

## vi. International Placement table

Alumni who report having accepted an internationally-based job in the Career Exit Survey may also indicate the U.S. state where their employer is located (see the `work_location_country` variable). These country (and employer name) responses are grouped, counted, and included in a table.

Code to produce this widget can be found in the `internationalPlacement_table.R` script and uses the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/c7bd6fdd-034c-411b-9b91-77dbeabc4cc2" width="400">

## vii. Geographic Comparison plot

Work locations are grouped into the following three categories (during the pre-dashboard data cleaning stage): Domestic (California), Domestic (Out of State), & International. These generalized locations are grouped, counted, and visualized as a bar plot, where the length of the bars represents the percentage of alumni who work in each location.

Code to produce this widget can be found in the `geographicComparison_plot.R` script and uses the `meds_placement` & `mesm_placement` data frames.

<img src="https://github.com/user-attachments/assets/f1ddb5d2-ba1b-42df-88c8-7d3ec221c41f" width="400">

# C. Text

While some text elements are static (i.e. won't change from update to update; e.g. the *Race and Background Reporting Definitions* text box on the **Demographics** tab), others have required manual (and easy-to-forget) updates to reflect newly-added data. These text elements are now (as of June 2025) rendered as uiOutputs, and are updated automatically using variables which are generated by the dashboard's data:

## i. About page footer text

This small footer is rendered on the **About this Dashboard** page, and indicates the date (month / year) of the last dashboard update. Code to produce this text can be found in the `footer_date_text.R` script.

<img src="https://github.com/user-attachments/assets/93f879e7-2473-469a-a1eb-7669bf659468" width="200">

## ii. About the MEDS/MESM Career Data text

Short descriptive text that is rendered on the **Career Outcomes** page, and provides some critical context for both MEDS and MESM career data. Code to produce this text can be found in the `career_data_text.R` script.

<img src="https://github.com/user-attachments/assets/087af125-5a8b-4bda-8304-7a69a8be2f6d" width="300">

## iii. About Bren's Programs & Demographics Data text

Short descriptive text that is rendered on the **Demographics** page, and provides some background information on the MEDS, MESM & PhD programs, as well as some critical context for understanding the source data. Code to produce this text can be found in the `demographics_programs_text.R` script.

<img src="https://github.com/user-attachments/assets/0fe197d5-71a9-4ba4-acf5-c6249cf6dec7" width="300">

## iv. Where are students coming from? text

A caption for the global heat map, which visualizes which US states and international countries students come from to attend Bren. Code to produce this text can be found in the `student_origin_text.R` script.

<img src="https://github.com/user-attachments/assets/35589dc7-2a9e-4318-8ef0-21880100df4e" width="400">

---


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