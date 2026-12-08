# Data Jobs Intelligence
### What do employers actually ask for when they hire for data roles?

A data analysis project that looks at **1,569 real data-job postings** from LinkedIn Job Postings (2023 - 2024) on Kaggle and turns them into plain-English answers: which roles are most common, which tools matter, how much experience employers want, what working terms they offer, and how often they share pay.

![Python](https://img.shields.io/badge/Python-3-blue) ![pandas](https://img.shields.io/badge/pandas-data%20analysis-lightgrey) ![Jupyter](https://img.shields.io/badge/Jupyter-notebooks-orange) ![Status](https://img.shields.io/badge/status-portfolio%20project-green)

---

## At a glance

| | |
|---|---|
| **Postings analysed** | 1,569 data-related jobs, picked out of 123,849 postings |
| **Employers** | roughly 950 companies |
| **Biggest role group** | Data Analyst: 408 postings (26%) |
| **Entry-level share** | 17% of postings are labelled entry level, and 28% state no level at all |
| **Pay transparency** | only 1 in 3 postings (32%) shows a salary |
| **Where the data comes from** | United States, listings from around April 2024 |

---

## Why this project?

People starting a data career are told to "learn Python and SQL", but it is hard to see **what employers really want, role by role**. Training providers and recruiters have the same blind spot. This project uses real job postings to replace guesswork with numbers.

**Questions answered**
1. Which data roles are advertised most often?
2. Which skills and tools appear most in these postings, and how does that differ by role?
3. How much experience do employers ask for, and how common are entry-level jobs?
4. Are these jobs full-time, contract, or something else?
5. How much do postings pay, when they say?
6. Which industries are hiring?

---

## What I found

### 1. Data analyst is the most advertised role, with data engineering a close second
Data analysts account for **408 postings (26%)** and data engineers for **398 (25%)**, followed by data scientists (246, 16%), machine-learning and AI roles (128, 8%) and BI developers/analysts (96, 6%). Database administrators (128) and data architects (100) make up much of the rest.

### 2. Two skills dominate: SQL and Python
**SQL appears in about 60%** of postings and **Python in about 54%**. No other tool comes close (cloud platforms AWS and Azure sit at roughly a quarter and a fifth). What you need depends on the role:

- **Data analysts:** SQL (about 60%), then a dashboard tool and Python (about a third). Tableau and Power BI show up at nearly the same rate (about 20% each), so neither has an edge.
- **Data scientists:** Python in **about 86%** of postings.
- **Data engineers:** SQL, Python and cloud platforms.

![Figure 2 — The most requested skills in data jobs](reports/figures/02_top_skills.png)

![Figure 3 — Which skills each role asks for](reports/figures/03_skills_by_role.png)

### 3. Most postings want experience, but entry-level roles exist, and analysts have the most
Of all postings, **46% target mid-to-senior people** and **17% are entry level**. Another **28% do not state a level**, so the true entry-level share could be higher. Among entry-level postings, **data analyst is the largest group (116 of 272, 43%)**. Internships are very rare (9 postings, under 1%).

![Figure 1 — Who is hiring? Postings by experience level](reports/figures/01_experience_levels.png)

### 4. Roughly one in three postings is contract work, and analysts see the most of it
**66% of postings are full-time and 30% are contract.** Data analyst roles are the most contract-heavy (about 40%), while data-science roles are mostly full-time (about 80%).

![Figure 4 — Full-time vs contract work, by role](reports/figures/04_employment_type_by_role.png)

### 5. Pay is often hidden, and analyst salaries sit below the other roles
Only **509 of 1,569 postings (32%)** state a salary. Among those, the typical (median) advertised pay for data analysts is **about $100,000**, compared with about $122,000 for BI roles, about $140,000 for data engineers, about $160,000 for data scientists and about $176,000 for ML/AI roles. For analysts, typical pay rises from about **$91,000 at entry level to about $120,000 at mid-senior level**.

![Figure 5 — Typical advertised salary by role](reports/figures/05_median_salary_by_role.png)

![Figure 6 — How advertised salary grows with experience](reports/figures/06_salary_by_experience.png)

### 6. Hiring comes from many industries
<<<<<<< HEAD
About **32% of postings are explicitly marked remote**; the rest do not say either way (that does not mean on-site). Industry results show **IT Services and IT Consulting, Staffing and Recruiting, and Software Development** leading.
=======
About **32% of postings are explicitly marked remote**; the rest do not say either way (that does not mean on-site). Industry results show **IT Services and IT Consulting**, **Staffing and Recruiting** and **Software Development** leading.
>>>>>>> 60352e2 (Update README: fix links, remove outdated sections)

![Figure 7 — Industries with the most data-job postings](reports/figures/07_top_industries.png)

---

## What this means in practice

| If you are... | Takeaway |
|---|---|
| **A job seeker** | Build SQL and Python first. Aim at analyst titles for entry-level openings, and be ready for contract roles. Do not rely on internship postings. |
| **A recruiter or employer** | Share pay ranges and fill in the experience-level field. Two-thirds of postings hide pay and over a quarter hide the level. |
| **A trainer or educator** | Teach SQL and Python as the common core, with role tracks on top (BI tools for analysts, cloud for engineers, Python and ML libraries for scientists). |

---

## How I did it

1. **Collected and filtered:** started from 123,849 postings and kept the 1,569 whose titles are data-related (analyst, scientist, engineer, BI, ML/AI, database, architect).
2. **Grouped:** sorted titles into 17 specific roles and 6 broad categories.
3. **Cleaned carefully:** kept missing information visible instead of filling it in (for example, salaries missing for 68% of postings were *not* estimated), flagged suspicious salary values for review, and gave unknown experience levels their own category.
4. **Explored:** compared roles, experience levels, work types, pay, skills and industries using charts and summary tables.

**Skills shown in this project:** data cleaning and handling missing data · exploratory data analysis · data visualisation · text analysis of job descriptions · asking clear business questions · communicating findings for non-technical readers

**Tools:** Python · pandas · NumPy · Matplotlib · Seaborn · Jupyter Notebook

---

## Honest limits

- **United States, around April 2024.** This is a snapshot of one market, not the current Kenyan or global job market.
- **A sample, not the whole market.** The data comes from one job platform, and staffing and consulting firms are heavily represented.
- **Pay is partial.** Only 32% of postings show a salary, and the companies that share pay may differ from those that do not.
- **Experience level is missing for 28%** of postings, so entry-level shares are estimates.
- **Skill counts come from keyword matching** in job descriptions, so they are good for broad comparisons but not exact.
- **Descriptive only.** The project shows patterns; it does not show what causes them.
- **Small groups.** Some breakdowns (internships, some role-by-level pay figures) have very few postings and should not be over-read.

---

## Data

A public LinkedIn job-postings dataset (2023–2024): `postings.csv`, `job_skills.csv`, `skills.csv`, `company_industries.csv`.
<<<<<<< HEAD
**Source:** *[https://www.kaggle.com/datasets/arshkon/linkedin-job-postings]*
=======
**Source:** *https://www.kaggle.com/datasets/arshkon/linkedin-job-postings*. 
>>>>>>> 60352e2 (Update README: fix links, remove outdated sections)

---

## Project structure

```
data_jobs_intelligence/
├── data/
│   ├── raw/                  # original files (not included)
│   └── processed/            # filtered and cleaned data created by the notebooks
├── notebooks/
│   ├── 01_data_understanding_fixed.ipynb   # load, filter, group roles
│   ├── 02_data_cleaning_fixed.ipynb        # cleaning and missing-data handling
│   └── 03_eda_cleaned_fixed.ipynb          # analysis and charts
├── reports/
│   └── figures/              # charts used in this README
└── README.md
```

## Run it yourself

1. Download the four raw files and place them in `data/raw/`.
2. Install: `pip install pandas numpy matplotlib seaborn jupyter`
3. Open the notebooks from inside the project folder and run them **in order**, from top to bottom: `01` → `02` → `03`.

---

## What I would do next

- Add posting dates to see how demand changes over time
- Check skill matching against a hand-labelled sample
- Build an interactive dashboard so non-technical users can filter by role, level and employment type

---

## About me

**Gertrude Teresia** 

[![GitHub](https://img.shields.io/badge/GitHub-gertrudeteresia-181717?logo=github&logoColor=white)](https://github.com/gertrudeteresia)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Gertrude%20Teresia-0A66C2?logo=linkedin&logoColor=white)](https://www.linkedin.com/in/gertrude-teresia-52b431237)
