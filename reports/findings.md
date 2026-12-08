# Data Jobs Intelligence — Findings and Recommendations

**Prepared:** 8 December 2026 · **Basis:** three analysis notebooks (`01_data_understanding`, `02_data_cleaning`, `03_eda_cleaned`)
**Status:** Descriptive analysis of a US job-postings sample. Figures are as reported by the notebooks; items marked ⚠ are fragile and explained in `PROJECT_AUDIT.md`.

---

## 1. Executive summary

People entering data careers are told to learn "Python, SQL and a dashboard tool", but the evidence behind that advice is rarely quantified by role or seniority. This project filters **1,569 data-related postings** (1.27% of 123,849) from a LinkedIn-style postings dataset and describes the roles, skills, experience levels, work types, salaries and employers involved.

What the data say, with the reliability of each:

1. **SQL and Python dominate.** SQL appears in **60.4%** of postings and Python in **53.6%**; nothing else exceeds 27%. *(Reliable for SQL/Python; other skills need validation.)*
2. **The right skill depends on the role.** Python is mentioned in **85.8%** of Data Scientist and **78.1%** of ML/AI postings but only **34.1%** of Data Analyst postings, where SQL (**60.3%**) and Excel (**36.0%**, probably overstated) lead.
3. **Data Analyst and Data Engineer are near-equal in volume** (408 vs 398 postings; 26.0% vs 25.4%). The notebook's "Data Engineering" total of 648 (41.3%) bundles in 128 database administrators and 100 architects.
4. **Seniority skews high.** Among the 1,130 postings that state a level, **64.4%** are Mid-Senior and **24.1%** Entry level; **internships are 9 postings (0.8%)**. ⚠ 28.0% of postings have no level.
5. **Pay is disclosed in only 32.4% of postings.** Among the 509 that disclose, the median is **$136,240**; Data Analyst median is **$99,920** (n=130) vs Data Scientist **$161,100** (n=88). ⚠ Unit errors and one $6.9M value affect means, not medians.
6. **Employers are often intermediaries.** Roughly half of the 947 companies are IT services or staffing firms (≈48%, read from the chart), and 29.6% of postings are contract.

**Bottom line:** the descriptive picture (SQL + Python first; analyst roles are the largest entry-level pool but contract-heavy; most pay data are missing) is plausible and useful. Several specific numbers will move once the data-quality issues in §5 and §10 are fixed. The data are a **US snapshot from about April 2024** and do not describe the Kenyan market.

---

## 2. Business problem

**Problem.** Job seekers, training providers and employers lack a quantified, role-specific view of what data jobs actually ask for: which tools, what experience, what working terms, and what pay is advertised.

**Who experiences it.** Early-career analysts deciding what to learn; bootcamps and universities designing curricula; recruiters benchmarking postings.

**Information gap.** Existing advice is anecdotal; salary and entry-level supply are particularly opaque.

**Decisions the findings can inform.** What to prioritise in a learning plan; how to position for entry-level roles; which skills a curriculum should anchor on; what pay transparency looks like today.

**Grounding.** This statement reflects only what the notebooks analyse (titles, skills, level, work type, salary, industry). The notebooks do not address geography, time trends or employer behaviour, so this report does not either.

---

## 3. Research questions

**Main:** *What do advertised data-related jobs in this dataset look like in terms of role, required skills, experience level, working terms and pay?*

Supporting:
1. Which data job titles and role categories are most common?
2. Which technical skills appear most often, and how does that differ by role and level?
3. How are postings split across experience levels, including internships?
4. How are postings split across full-time, contract, part-time and internship?
5. How is advertised salary distributed overall and by role and level?
6. Which industries do the hiring companies belong to?

Not answered by the notebooks: remote vs on-site (objective listed but not analysed), location, time, employer concentration.

---

## 4. Data overview

| Item | Value |
|---|---|
| Raw postings | 123,849 rows × 31 columns (`postings.csv`) |
| Data-related subset | 1,569 postings (1.27%), 947 companies |
| Role taxonomy | 17 specialisations → 6 categories |
| Skill table | 213,768 rows (all postings; generic categories such as Marketing or Sales; not used) |
| Industry table | 24,375 rows raw → 947 matched companies |
| Geography | United States (all visible locations); 273 postings (17.4%) have only "United States" |
| Time | Not analysable (timestamp dropped). Displayed rows were listed between 11 and 18 April 2024 |
| Source | Not stated in the notebooks. Schema matches the public LinkedIn job-postings dataset on Kaggle (**to be confirmed and cited**) |

**Role mix**

| Category | Postings | Share |
|---|---|---|
| Data Engineering (umbrella) | 648 | 41.3% |
| Data Analyst | 408 | 26.0% |
| Data Scientist | 246 | 15.7% |
| ML / AI | 128 | 8.2% |
| BI / Analytics | 96 | 6.1% |
| Other | 43 | 2.7% |

Inside the umbrella: Data Engineer 398 (25.4%), Database Administrator 128 (8.2%), Data Architect 100 (6.4%), Analytics Engineer 22 (1.4%).

---

## 5. Data-quality assessment (summary)

| Issue | Extent | Effect on findings |
|---|---|---|
| Salary not disclosed | 1,060 of 1,569 (67.6%) | All pay results describe disclosers only |
| Salary unit/extreme values | ≥3 values < $100; one $6,900,400 | Means unreliable; medians used here |
| Experience level missing | 439 (28.0%) | Experience results carry bounds |
| Remote variable | Remote or missing only; 496 remote (31.6%) | On-site/hybrid cannot be estimated |
| Free-text skills | `skills_desc` 99.1% empty | Skills come from regex over descriptions |
| Repeated descriptions | 170 (10.8%); DataAnnotation 38 postings (2.4%) | Inflates counts of skills and Data Analyst roles |
| Median imputation (notebook 02) | Fills the 67.6% missing salaries | Shifts the median up by 7.6%; **not used here** |
| Pipeline integrity | EDA ran on the pre-cleaning file | Reported figures are on un-imputed data, which is the safer state for salary |

Cleaning did not by itself make the dataset reliable. See `PROJECT_AUDIT.md` for the full register.

---

## 6. Methodology

1. **Filter:** keep postings whose title matches a list of data-related phrases (data analyst/scientist/engineer, BI, ML/AI, DBA, architect, quantitative analyst).
2. **Classify:** first-match rules assign a specialisation, then a broad category.
3. **Skills:** 52 skills searched with regular expressions over posting descriptions; a posting counts once per skill.
4. **Describe:** counts and shares, cross-tabulations, medians and IQRs; salary charts use a log scale and a 99th-percentile cap (at $300,000).
5. **Limits of method:** no significance testing, no confidence intervals, no validation of the regex matches, no deduplication.

---

## 7. Detailed analytical findings

Each finding gives the observation, evidence, source in the notebooks, meaning, and limitation. Evidence strength: **High** / **Medium** / **Low**.

### F1. SQL and Python are the common core
- **Observation:** SQL and Python are the only skills in more than half of postings.
- **Evidence:** SQL 948 (60.4%), Python 841 (53.6%); next AWS 411 (26.2%), Azure 350 (22.3%), ETL 313 (19.9%), Spark 276 (17.6%), R 269 (17.1%), Power BI 255 (16.3%), Tableau 226 (14.4%), Excel 218 (13.9%).
- **Source:** notebook 03, "Most Frequently Requested Technical Skills".
- **Meaning:** SQL and Python are the safest first investments for any data role.
- **Limitation:** counts reflect mentions in text, not requirements; 160 postings (10.2%) matched no skill; Spark, R, Excel, Oracle, REST are likely inflated by false matches. **Strength: High for SQL/Python, Low for the rest.**

### F2. Skill profiles differ sharply by role
- **Evidence (share of postings in role):**

| Skill | Data Analyst (408) | BI/Analytics (96) | Data Scientist (246) | Data Engineering (648) | ML/AI (128) |
|---|---|---|---|---|---|
| SQL | 60.3% | 84.4% | 59.3% | 68.4% | — |
| Python | 34.1% | 24.0% | 85.8% | 53.2% | 78.1% |
| Excel | 36.0% | 26.0% | — | — | — |
| Tableau | 20.6% | 37.5% | 18.3% | — | — |
| Power BI | 19.9% | 66.7% | — | — | — |
| R | 15.0% | 14.6% | 56.9% | — | — |
| AWS | 7.8% | — | 24.0% | 42.4% | 26.6% |

(— = not among that role's printed top-8.)
- **Source:** notebook 03, "Job Category and Required Skills".
- **Meaning:** an analyst profile is SQL + Excel + one BI tool + Python; a scientist profile is Python + R + SQL; engineers need cloud (AWS 42.4%, Azure 38.6%) and Spark. Tableau and Power BI appear at near-identical rates in Data Analyst postings (20.6% vs 19.9%), so the data do not favour one; BI-titled roles lean Power BI (66.7% vs 37.5%).
- **Limitation:** category sizes depend on the title filter; "Data Engineering" is an umbrella; Excel is probably overstated. **Strength: Medium.**

### F3. Entry-level supply is dominated by analyst roles, but depends on a missing field
- **Evidence:** 272 Entry-level postings (24.1% of 1,130 with a level; 17.3% of all). By category: Data Analyst 116 (42.6%), Data Engineering 82 (30.1%), Data Scientist 58 (21.3%), ML/AI 9, Other 6, BI 1. Within Data Analyst, 116 of 291 postings with a level are Entry (39.9%).
- **Source:** notebook 03, "Experience Level Distribution" and "Key Multivariate Insights".
- **Meaning:** among roles that state a level, analyst roles are the largest entry-level pool.
- **Limitation:** 439 (28.0%) postings, including 117 of 408 Data Analyst postings, have no level. The Data Analyst entry share could be anywhere from **28.4% to 57.1%**. **Strength: Medium.**

### F4. Internships are almost absent
- **Evidence:** Internship level: 9 postings (0.8% of those with a level, 0.6% of all); Internship work type: 11 (0.7%). Data Analyst internships by level: 2.
- **Source:** notebook 03, experience and work-type sections.
- **Meaning:** in this dataset there is essentially no internship market to describe; entry-level and associate roles are the realistic route.
- **Limitation:** may reflect how employers tag postings, or the sample. Any pay or skill statement about internships rests on 1–3 postings. **Strength: High that they are rare here; none on their content.**

### F5. Work terms: two-thirds full-time, almost a third contract; analysts most contract-heavy
- **Evidence:** Full-time 1,042 (66.4%), Contract 465 (29.6%), Part-time 28 (1.8%), Internship 11, Other 11, Temporary 8, Volunteer 4. Contract share by role: Data Analyst 40.4%, Data Engineering 32.6%, BI 29.2%, ML/AI 17.2%, Data Scientist 15.0%. Entry-level Data Analyst: Full-time 78, Contract 25, Part-time 13.
- **Source:** notebook 03, "Work Type Distribution" and bivariate/multivariate sections.
- **Meaning:** an analyst entering this market should expect a high chance of contract terms.
- **Limitation:** repeated DataAnnotation-type postings and intermediary employers may inflate the analyst contract share (untested). **Strength: Medium.**

### F6. Advertised pay is scarce and unevenly distributed
- **Evidence:** 509 of 1,569 (32.4%) postings disclose pay. Median $136,240; P95 $225,000; P99 $300,000; max $6,900,400; skewness 21.34. Disclosure by role: Data Analyst 31.9% (130/408), Data Engineering 29.9%, Data Scientist 35.8%; Entry-level Data Analyst only 22.4% (26/116).

| Category | n | Median |
|---|---|---|
| Other | 19 | $184,000 |
| ML / AI | 42 | $175,650 |
| Data Scientist | 88 | $161,100 |
| Data Engineering | 194 | $140,400 |
| BI / Analytics | 36 | $122,400 |
| Data Analyst | 130 | $99,920 |

- **Source:** notebook 03, "Salary Distribution", "Salary by Job Category".
- **Meaning:** advertised pay rises with technical depth, with analysts at the low end; and pay data are thin exactly where early-career readers most need them.
- **Limitation:** disclosers may differ from non-disclosers (potential explanation, untested); ≥3 sub-$100 values and one $6.9M value; "Other" is n=19. **Strength: Medium for the ranking of medians; Low for dollar precision.**

### F7. Salary rises with level, but small groups limit precision
- **Evidence:** all roles: Associate $91,250 (n=38), Entry $114,938 (n=84), Mid-Senior $141,650 (n=285), Director $195,000 (n=11), Internship $55,442 (n=3). Data Analyst: Associate $73,890 (n=14), Entry $90,650 (n=26), Mid-Senior $119,800 (n=68) — Entry → Mid-Senior **+32.2%**. Data Scientist: Entry $122,199 (n=28), Mid-Senior $167,500 (n=39) — **+37.1%**.
- **Source:** notebook 03, "Salary by Experience Level" and "Multivariate Analysis".
- **Meaning:** moving from entry to mid-senior is associated with roughly a third more advertised pay in the two largest analytical roles. (Association in advertisements; not a measure of earnings progression.)
- **Limitation:** Associate pays less than Entry for Data Analysts, which is unexplained (43.6% of Data Analyst Associates are contract — one possible, untested explanation). 88 salaried postings (17.3%) have no level and are excluded. **Strength: Medium.**

### F8. Full-time vs contract pay at Mid-Senior
- **Evidence:** Full-time median $150,300 (n=186) vs Contract $135,200 (n=88).
- **Source:** notebook 03, "Salary × Work Type × Experience Level".
- **Meaning:** advertised contract pay is lower than full-time at the same level in this sample.
- **Limitation:** hourly-to-annual conversion for contract roles is not verified (a contract Director "salary" of $72 appears in the output). **Strength: Low-Medium.**

### F9. Employers: intermediaries are prominent (company counts, not postings)
- **Evidence (approx., read from chart):** IT Services and IT Consulting ≈321 companies (≈34% of 947), Staffing and Recruiting ≈134 (≈14%), Software Development ≈113 (≈12%), Financial Services ≈59, Hospitals and Health Care ≈39. DataAnnotation alone has 38 postings (2.4%).
- **Source:** notebook 03, "Industries Hiring Data Professionals" (the chart's axis says "postings" but it counts companies).
- **Meaning:** many "employers" are consultancies or recruiters rather than end-users, which fits the high contract share.
- **Limitation:** counts are companies, not postings; values are read off a chart. **Strength: Low-Medium.**

### F10. Remote flag
- **Evidence:** 496 postings (31.6%) are flagged remote; the other 1,073 (68.4%) have no flag.
- **Meaning:** about a third of postings explicitly allow remote work; the rest are *unknown*, not on-site.
- **Limitation:** the field cannot distinguish on-site from hybrid. **Strength: Medium.**

---

## 8. Key insights

1. **Learn SQL and Python first; choose the rest by target role.** (F1, F2)
2. **Analyst roles are the largest explicit entry-level pool, with the highest contract share.** (F3, F5)
3. **Internships barely exist in this data; entry-level and associate titles are the route in.** (F4)
4. **Advertised pay for analysts is meaningfully below scientist/engineer pay and is disclosed less often at entry level.** (F6, F7)
5. **BI tool choice is open for analysts; role titles with "BI" lean Power BI.** (F2)
6. **Missing fields (level, pay, remote) limit every conclusion; "no data" is itself the biggest finding about transparency.** (F3, F6, F10)

---

## 9. Evidence-based recommendations

### 9a. Directly supported by findings

| # | Stakeholder | Finding addressed | Proposed action | Evidence | Expected benefit (hypothesis) | Priority |
|---|---|---|---|---|---|---|
| R1 | Job seekers | F1 | Make SQL the first skill, Python second, with project evidence for both | SQL 60.4%, Python 53.6% of postings; SQL 60.3% in analyst roles | Qualifies you for the most postings | High |
| R2 | Job seekers (analyst track) | F2 | Build around SQL + Excel + one BI tool + Python; add R only if targeting science roles | DA: SQL 60.3%, Excel 36.0%⚠, Python 34.1%, Tableau 20.6%, Power BI 19.9%, R 15.0% | Aligns the portfolio to the role mix | High |
| R3 | Job seekers | F2 | Treat Tableau vs Power BI as an open choice; master one and show you can translate to the other | 20.6% vs 19.9% in DA; Power BI 66.7% vs Tableau 37.5% in BI roles | Avoids over-investing in either | Medium |
| R4 | Job seekers | F3, F5 | Target "Entry level" and "Associate" analyst roles and be open to contract-to-hire | 116 entry-level DA postings; 21.6% of them contract (25/116) | More realistic pipeline | High |
| R5 | Job seekers | F4 | Do not plan around internship postings in US-style boards; broaden to entry and junior titles | 9–11 internship postings of 1,569 | Avoids an empty search space | High |
| R6 | Employers/recruiters | F6 | Publish pay ranges, especially for entry-level analyst roles | Only 32.4% disclose; entry-level DA 22.4% | Better-matched applicants (untested: needs applicant data) | Medium |
| R7 | Employers/recruiters | F3 | Always complete the experience-level field | 28.0% of postings missing | Postings become discoverable and comparable | Medium |
| R8 | Training providers | F1, F2 | Anchor curricula on SQL + Python; offer role tracks (analyst: Excel + BI; engineer: cloud + Spark; scientist: Python + R) | Findings F1–F2 | Curriculum matches demand | High |
| R9 | Training providers | F3, F4 | Pair training with employer-supported entry-level or internship placements | Internships ≈0.6% of postings | Creates the missing entry route | Medium |

### 9b. Exploratory — require further research before acting

| # | Stakeholder | Suggestion | What would be needed |
|---|---|---|---|
| E1 | Employers | Clarify whether high contract shares are by design or an intermediary effect | Employer-type split, deduplicated data |
| E2 | Policymakers/workforce bodies | Consider pay-transparency incentives | Time series, state-level comparison — not supported by this snapshot |
| E3 | Job seekers in Kenya | Replicate this analysis on Kenyan postings before applying any figure locally | Kenyan job data (not in this project) |
| E4 | Training providers | Add soft-skill and credential demand to the analysis | Extend skill dictionary beyond tools |

---

## 10. Analytical limitations

- **Geography and age.** US postings, displayed rows from April 2024; no Kenyan data.
- **Selection.** LinkedIn-sourced; likely over-represents large and intermediary employers; no statement of how the sample was drawn.
- **Missing fields.** 67.6% no pay; 28.0% no level; 68.4% remote unknown.
- **Measurement.** Skills are text matches, unvalidated; salary has unit and outlier errors.
- **Duplicates.** 10.8% of postings share descriptions.
- **Inference.** Descriptive only; no tests, no intervals; nothing here is causal.
- **Pipeline integrity.** The EDA notebook does not use the cleaned file; figures should be re-confirmed after the audit fixes.

---

## 11. Proposed next steps (ranked)

1. Make the pipeline reproducible; restart-and-run-all in order; export figures. 
2. Rebuild the salary treatment (no imputation, annualise, flag implausible values, report n and intervals).
3. Deduplicate and re-run headline numbers with and without DataAnnotation.
4. Validate the skill regexes on a hand-labelled sample of about 100 postings.
5. Broaden and test the title filter (business analyst, data analytics, reporting).
6. Restore posting date and applications-per-posting; add time and competition views.
7. Handle missing experience level explicitly; consider a simple classifier to recover it.
8. Parse location to state level; add remote share by role.
9. Add confidence intervals and tests for role and level comparisons.
10. Build a filterable dashboard once 1–6 are done.