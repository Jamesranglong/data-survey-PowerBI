# Data Survey — Power BI Dashboard

> An interactive Power BI dashboard built to explore the real-world landscape of data careers — salaries, job satisfaction, programming languages, and barriers to entry — based on survey responses from 630 data professionals worldwide.

---

## Project Overview

This project is part of the **Alex The Analyst Bootcamp** portfolio series. The goal was to take a raw survey dataset, clean and transform it inside Power BI using Power Query, and build a compelling, insight-driven dashboard from scratch.

The dataset was collected from data professionals across various roles, industries, and countries, capturing their experience with salary, work-life balance, career transitions, and more.

---

## Files in This Repository

| File | Description |
|------|-------------|
| `Data_survey_project.pbix` | The Power BI report file — open this in Power BI Desktop |
| `Power_BI_-_Final_Project.xlsx` | Raw survey data used as the data source |
| `README.md` | Project documentation (you are here) |

---

## Dataset Summary

- **Source:** Data Professional Survey (collected via online form, June 2022)
- **Respondents:** 630 data professionals
- **Geography:** Global — United States, India, United Kingdom, Canada, and 50+ other countries
- **Survey Questions Covered:**

| # | Question |
|---|----------|
| Q1 | Current job title / role |
| Q2 | Did you switch careers into data? |
| Q3 | Current yearly salary (USD) |
| Q4 | Industry of employment |
| Q5 | Favorite programming language |
| Q6 | Job satisfaction ratings (salary, work/life balance, coworkers, management, upward mobility, learning) |
| Q7 | Difficulty breaking into data |
| Q8 | Most important factor when looking for a new job |
| Q9 | Gender |
| Q10 | Age |
| Q11 | Country of residence |
| Q12 | Highest level of education |
| Q13 | Ethnicity |

---

## Tools & Skills Used

- **Power BI Desktop** — report building, DAX measures, visualizations
- **Power Query (M Language)** — data cleaning and transformation
- **Microsoft Excel** — raw data format
- **DAX** — calculated columns and KPI measures

---

## Data Cleaning Steps (Power Query)

The raw data required significant cleaning before visualization:

- **Salary column** was a range string (e.g., `"41k-65k"`) → split and averaged to create a usable numeric `Average Salary` column
- **Job title column (Q1)** had many free-text "Other (Please Specify)" entries → standardized into clean role categories
- **Industry column (Q4)** and **Country column (Q11)** similarly had long-tail custom entries → grouped into broader buckets
- **Programming language column (Q5)** had write-ins → cleaned and standardized
- Removed unnecessary metadata columns (Browser, OS, City, Referrer, Time Spent) not relevant to the analysis
- Handled blank/null satisfaction scores across Q6 sub-questions

---

## Dashboard Visuals

The final dashboard includes the following visualizations:

| Visual | Insight |
|--------|---------|
| **KPI Cards** | Total survey takers, Average Age of respondents |
| **Treemap** | Survey respondents by Country |
| **Stacked Bar Chart** | Average salary by job title |
| **Donut Chart** | Favorite programming language by vote share |
| **Gauge Charts** | Happiness with salary (avg score out of 10), Happiness with work/life balance (avg score out of 10) |
| **Bar Chart** | Difficulty breaking into data (Very Easy → Very Difficult) |
| **Column Chart** | Favorite programming language by job title |

---

##  Key Insights

-  **Python dominates** as the most popular programming language across all data roles
-  **Data Scientists and Data Engineers** report the highest average salaries
- **Salary satisfaction is low** — the average happiness score with pay is around **4.3 / 10**
- **Work/life balance scores higher** than salary satisfaction at around **5.7 / 10**
- The majority of respondents found breaking into the data field **"Difficult"** or **"Very Difficult"**
- The **United States and India** make up the largest share of survey respondents
- A significant portion of data professionals came from **career switchers**, not traditional data backgrounds

---

## How to Use This Project

1. **Clone or download** this repository
2. Open **`Data_survey_project.pbix`** in [Power BI Desktop](https://powerbi.microsoft.com/desktop/) (free to download)
3. If prompted, update the data source path to point to **`Power_BI_-_Final_Project.xlsx`** on your machine
4. Explore the interactive dashboard — slicers and filters are available to drill down by role, country, and more

> ⚠️ Power BI Desktop is required to open `.pbix` files. It is free and available for Windows only.

---

## Dashboard Preview

 


![Dashboard Preview](dashboard_preview.png)

---

## 🎓 About This Project

This project was built as part of the **[Alex The Analyst Bootcamp](https://www.alextheanalyst.com/)** — a hands-on portfolio-building program for aspiring data analysts. It covers the full workflow from raw data to published dashboard, demonstrating skills in:

- Data wrangling and cleaning
- Exploratory data analysis (EDA)
- Business intelligence and storytelling
- Dashboard design and UX

---

##  Author

**[James Halam]**  
Aspiring Data Analyst | Power BI • SQL • Python • Excel • Tableau 

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://www.linkedin.com/in/jameshalam/)
[![GitHub](https://img.shields.io/badge/GitHub-Follow-black?logo=github)](https://github.com/Jamesranglong)

---

## 📄 License

This project is open source and available under the [MIT License](LICENSE).
