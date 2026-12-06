# COVID-19 Vaccination – Relational Database & SQL Analysis

**SQL (SQLite) · ER modelling · Normalisation · Excel** | RMIT Database Concepts course project, Semester 1 2025 (High Distinction) | Individual

I turned nine messy public CSV files about COVID-19 vaccinations into a clean relational database, then used SQL to answer questions such as *"Which countries vaccinated faster than the global average, and when?"*

![Countries with above-average quarterly vaccine growth](images/d2_chart.png)

---

## The problem

The raw data comes from [Our World in Data](https://github.com/owid/covid-19-data) and was not built to be queried:

- **Repeated data:** country details were copied onto every daily row.
- **Multi-value fields:** a single cell could list several vaccines (e.g. "Moderna, Pfizer/BioNTech").
- **No keys:** nothing linked one file to another reliably.

## Database design

I designed an **ER model** and normalised the data into linked tables, each with a primary key and foreign keys:

![ER diagram](images/er_diagram.png)

- **Core entities:** `Country`, `Vaccine`, `Source`
- **Fact-style tables:** `Vaccination`, `Daily_Country_Data`, `US_State_Vaccination`, `Vaccination_by_Age`, `Manufacturer`
- **Link table:** `Country_Vaccine`. It splits the multi-vaccine cells into one row per country–vaccine pair.

## Analysis questions answered with SQL

| # | Question | Techniques |
|---|---|---|
| 1 | How did vaccination totals grow year on year (June 2021 → 2022 → 2023) for each country? | CTEs, self-joins, `NULLIF` for safe division |
| 2 | Which countries grew faster than the global average each quarter? | Date functions (`STRFTIME`), `CASE` quarters, period-over-period joins |
| 3 | For each vaccine type, which 5 countries held the largest share? | Window function `ROW_NUMBER() OVER (PARTITION BY …)` |
| 4 | How does each country's monthly total compare with the average for its data source? | Multi-table joins, ratios to a benchmark |
| 5 | Which of the top 3 vaccines (Pfizer, Moderna, AstraZeneca) rolled out fastest in 2022–23? | Date filtering, ranking, daily increments |

**Example (excerpt from question 2):** each country's quarter-on-quarter growth compared with the global average for that quarter.

```sql
WITH quarterly_data AS (
  SELECT location,
         STRFTIME('%Y', date) AS year,
         CASE WHEN STRFTIME('%m', date) IN ('01','02','03') THEN 'Q1'
              WHEN STRFTIME('%m', date) IN ('04','05','06') THEN 'Q2'
              WHEN STRFTIME('%m', date) IN ('07','08','09') THEN 'Q3'
              ELSE 'Q4' END AS quarter,
         MAX(total_vaccinations) AS cumulative_total
  FROM vaccination
  GROUP BY location, year, quarter
),
growth_rate AS ( /* this quarter's total ÷ last quarter's total, per country */ ... ),
global_avg  AS ( /* average of that growth rate across all countries */ ... )
SELECT gr.country, gr.quarter, gr.year,
       ROUND(gr.growth_rate - ga.global_gr, 4) AS diff_from_global
FROM growth_rate gr
JOIN global_avg ga ON gr.year = ga.year AND gr.quarter = ga.quarter
WHERE gr.growth_rate > ga.global_gr
ORDER BY gr.year, gr.quarter, diff_from_global DESC;
```

**What it showed:** the biggest jumps came in Q1 2021 (Denmark, Costa Rica and France), when programmes were scaling up from a very small base. From Q2 2021, the above-average list was led by countries whose rollouts started later. A growth *rate* exaggerates small starting numbers, so the chart caps extreme values to keep it readable.

## More results

| June totals, 2021–2023 | Top 5 countries per vaccine | Country vs source average |
|---|---|---|
| ![D1](images/d1_chart.png) | ![D3](images/d3_chart.png) | ![D4](images/d4_chart.png) |

## What I learned

- Design the model **before** loading the data. Fixing structure later is much harder.
- Use `NULLIF` whenever you divide. A previous-period total can be zero, which would otherwise break the query.
- A growth rate can mislead when the starting number is tiny, so check the base before calling something "fastest".

*This is a summary of a graded RMIT assessment. The full query set isn't published, to respect academic integrity rules. I'm happy to walk through it in an interview.*
