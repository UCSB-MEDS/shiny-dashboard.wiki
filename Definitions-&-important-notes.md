# Data source descriptions

## Bren Career Team's Job Placement Survey

Bren graduates (MEDS & MESM only) are prompted to fill out a job placement survey (hereafter referred to as the **"Career Exit Survey"**) , where they can report details of their first post-grad position. Surveys are distributed by the Bren Career Team, and graduates are reminded to complete it upon accepting their first offer. Data are collected from the time students graduate in June, to the following January (~6 months). Not all graduates end up filling out the survey, so the number of **survey respondents** (almost) always is less than the number of **graduates.** The results of this survey feed the **Career Outcomes** tab of the Bren Student Data Explorer.

There are **four** data sets (two for MEDS, two for MESM) that are generated from this survey, pre-processed / cleaned and used throughout the dashboard:

- **initial career placement (also referred to as "placement" or "initial placement"):** includes details about first job position taken upon completion of a Bren graduate degree program; only includes data for individuals who reported accepting an offer; separate data sets for MESM & MEDS graduates
- **active career placement (also referred to as "active placement" or "status"):** includes name, year, and job status; includes individuals who report taking time off from the job search or those who are actively searching (but have not accepted an offer yet); separate data sets for MESM & MEDS graduates

# Dashboard values / viz

## Career Outcomes tab

### Green career tab valueBox 

***(uses `meds_status` & `mesm_status` data frames)***

![Screenshot 2025-05-16 at 10 13 35 AM](https://github.com/user-attachments/assets/35303e16-2197-40bd-85be-db37e322ee36)

> X% job-seeking survey respondents from the class of 202X were employed within 6 months after graduation

Graduates report their post-graduation status (see `member_status` variable; e.g. secured a position, actively searching, or taking time off) in the Career Exit Survey. For the purposes of calculating the placement rate, only graduates who were actively seeking employment are included. The placement percentage is calculated as follows:

`Placement Rate (%) = (Number of graduates placed in a job) / (Total number of active job seekers who completed the survey)`

Graduates who indicate they are “taking time off from the job search” are excluded from the total number of survey respondents used in this calculation.

### Light blue career tab valueBox

***(uses `meds_placement` & `mesm_placement` data frames)***
 
![Screenshot 2025-05-16 at 10 13 47 AM](https://github.com/user-attachments/assets/f539f35d-cdb6-4fa3-82c6-a879da6492ed)

Graduates who report having accepted a job in the Career Exit Survey also report job satisfaction (see `placement_satisfaction` variable). The satisfaction percentage is calculated as follows:

`Satisfaction Rate (%) = (Number of placed graduates who select being "satisfied" or "very satisfied" with their initial job placement) / (Total number of placed graduates)`

### Dark blue career tab valueBox

***(uses `meds_placement` & `mesm_placement` data frames)***

![Screenshot 2025-05-16 at 10 13 41 AM](https://github.com/user-attachments/assets/43219d85-02ca-4a18-b7f7-595d9cb4a36b)

Graduates who report having accepted a job in the Career Exit Survey also indicate how they found that position (see the `job_source` variable). The job source percentage is calculated as:

**Job Source (%) = (Number of placed graduates who selected either "Bren School Network" or "Personal/Professional Contacts") / (Total number of placed graduates)**

Originally, only graduates who selected "Bren School Network" were included in this calculation. However, we believe this approach underrepresents the impact of the Bren Career Team’s services. While "Bren School Network" often refers to placements via Bren Connect or other school-sponsored events, the Career Team also plays a key role in preparing students to effectively network and build meaningful professional relationships. Including "Personal/Professional Contacts" better reflects the broader value of the training and support provided by the Career Team.