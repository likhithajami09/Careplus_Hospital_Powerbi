# CarePlus Hospital: Patient Care Operations Analytics (Power BI)

An end-to-end Power BI project analysing appointments, treatments, doctor workload and room use for a multi-specialty hospital.

## Business Problem
CarePlus Hospital's Operations and Patient Services teams wanted to understand patient demand, appointment behaviour, treatment outcomes, and how well doctors and rooms are used.

## Dataset
Six CSV files (patients, doctors, rooms, appointments, treatments, date_table). After cleaning: 400 patients, 3,000 appointments, 3,500 treatments, 80 doctors, 50 rooms (calendar year 2025).

## What I Did
1. **Data cleaning (Power Query):** fixed inconsistent casing and spaces, removed duplicate IDs (for example 3,505 to 3,500 treatments), and handled blanks without distorting averages.
2. **Data model:** one-to-many relationships, an active appointment-date link and an inactive treatment-date link used with USERELATIONSHIP.
3. **DAX:** measures and calculated columns for 13 KPIs, organised in display folders.
4. **Dashboards:** 5 objective pages plus an executive summary.

## Data Model
![Model view](screenshots/02_model_view.png)

## Dashboard Preview
![Executive summary](screenshots/08_executive_summary.png)
![Appointment demand](screenshots/03_demand.png)
![Treatment performance](screenshots/05_treatment.png)
![Doctors and rooms](screenshots/06_doctors_rooms.png)

## Key Insights
- Only 70.4% of 3,500 treatments were completed; 25.7% ended rescheduled, cancelled or no-show.
- Orthopedics had the weakest results: 62.0% completion and 13.2% no-shows, against 70.4% and 7.2% overall.
- Priority does not change care: Urgent patients waited 16.8 minutes against 15.7 for Routine, with the same completion rate.
- 8 doctors marked inactive were still linked to 355 treatments (10.1%), a record-keeping issue.
- Demand is steady (about 250 appointments a month); Kochi and Consultations lead, and value follows volume because every service has a similar average price.

## Recommendations
- Send reminders for Diagnostic Tests and in Vijayawada (9.4% no-show).
- Review Orthopedics scheduling and Emergency Care rescheduling.
- Set a waiting-time target for Urgent patients.
- Correct inactive-doctor records.

## Tools
Power BI Desktop, Power Query, DAX

## Files
- `CarePlus_Hospital_Analytics.pbix`: the Power BI report
- `exports/CarePlus_Hospital_Report.pdf`: the full report as PDF
- `docs/`: findings and recommendations

## Author
Likhi, B.Tech CSE (AI and ML) | [paste your LinkedIn link here]
