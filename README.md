# Heart Disease Analysis Dashboard

An end-to-end data analysis project using **Excel Power Query** for cleaning and **Power BI** for visualisation.

## Objective
To explore how recorded heart disease varies by age, gender, chest pain type and hospital.

## What is in the dashboard
| Section | What it shows |
|---|---|
| Summary cards | Total patients, patients with disease, disease rate, average age |
| Age Group | Disease rate by age group |
| Chest Pain Type | Disease rate by type of chest pain |
| Heart Rate | Disease cases and average maximum heart rate by age group |
| Hospital | Disease rate at each of the four hospitals |

The gender buttons filter the cards and charts to female or male patients.

## Screenshots
![Heart Disease Analysis Dashboard](dashboard.png)

## Dataset
[UCI Heart Disease](https://archive.ics.uci.edu/dataset/45/heart-disease): 920 patient records from Cleveland, Hungary, Switzerland and VA Long Beach.
Creators: Janosi, Steinbrunn, Pfisterer and Detrano. Licensed under CC BY 4.0.

## Data cleaning (Excel Power Query)
- Combined four files and added a Hospital column
- Renamed the unnamed columns
- Converted `?` values to blanks (missing)
- Treated zero cholesterol and blood pressure readings as missing
- Added Gender, Heart Disease and Age Group columns

## Dashboard (Power BI and DAX)
- Measures: Total Patients, Patients with Disease, Disease Rate, Average Age
- Charts by age group, chest pain type and hospital
- Gender filter buttons

## Key findings
- 509 of 920 patients (55.3%) had heart disease
- The rate rose from 32.5% (under 40) to 73.6% (61-70), then was 66.7% above 70 (only 24 patients)
- The rate was 63.2% for male and 25.8% for female patients
- Patients with no chest pain symptoms had the highest rate (79.0%)
- Rates differed widely by hospital, from 36.1% (Hungary) to 93.5% (Switzerland)

## Limitations
These patients were being examined for heart disease, so the rates do not represent the general population. The findings show associations, not causes. Some columns have many missing values.

## Files
- `Heart_Dashboard.pbix`: Power BI report
- `Heart_Clean.xlsx`: cleaned data
- `processed.*.data`: raw data

## Credits
Heart image generated with Gemini.
