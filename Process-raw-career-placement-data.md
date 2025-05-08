## Convert raw data to Google Sheets

1. Open the [Bren Dashboard](https://drive.google.com/drive/u/0/folders/0AEvUaJr6qqFLUk9PVA) shared Drive (Sam Shanny-Csik or Jamie Montgomery can provide access) and navigate to the [`data/career/raw-data/`](https://drive.google.com/drive/u/0/folders/1IVix2exiOE81QjVA043qR-NCz3Q1hnoJ) folder.
2. Create a new year folder (`YYYY/`, e.g. `2024/`) within both the [`MESM/`](https://drive.google.com/drive/u/0/folders/1IUWqLLfBxRWsRtw59ooW4xHWwxBrvR03) & [`MEDS/`](https://drive.google.com/drive/u/0/folders/19GzdzSdYK2w5710XWahvSQ_sijTByQ24) directories
3. Add both the **Initial Placement** and **Active Placement** files to the appropriate program/year directory
4. Convert all files to Google Sheets, as necessary -- open `.xlsx` file, then click **File** > **Save as Google Sheets**
5. Move any `.xslx` files to `data/career/raw-data/xlsx files (original)`, for organization's sake

## Get shareable links

We use the [`{googlesheets4}` package](https://googlesheets4.tidyverse.org/) to read raw data directly into `clean-career-data.qmd` (see [`career-data` repo](https://github.com/UCSB-MEDS/career-data/blob/main/wrangling.Rmd)). This requires a shareable link:

1. From an open Google Sheet, click **Share** > make sure **General access** is set to **"Restricted"** > **Copy link**. It should look something like this:

<img src="https://github.com/user-attachments/assets/8cc6ee9c-052c-4adb-8ad7-a7db164ff4c6" height="500">

## Process / clean data

The [`career-data` repository](https://github.com/UCSB-MEDS/career-data) houses three custom functions and one cleaning file (`clean-career-data.qmd`) which calls those functions to read in (`read_career()`) and process initial (`clean_placement()`)and active (`clean_status()`) placement data:

1. Open `clean-career-data.qmd` in your cloned `career-data` project
2. Add the shareable Google Sheets links to the appropriate lists in section `1. READ IN DATA`. *Do not delete links from past years.*