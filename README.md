# Data Analyst Job Market: What Pays and What's in Demand (SQL)

A PostgreSQL analysis of 2023 data job postings answering one practical question: **which skills should an aspiring data analyst learn, given both demand and pay?**

**Headline findings**
- **SQL is the most requested skill** in data analyst postings (about 92.6K postings), ahead of Excel (about 67K) and Python (about 57K).
- **The highest-paying remote analyst roles are mostly senior titles** (Director, Principal, Associate Director). Pay tracks seniority more than tooling.
- **Specialized and cloud skills pay more but appear in fewer postings.** The best balance of demand and salary came from tools like Snowflake, Python/pandas and Git.
- **Small samples distort the "top-paying skill" rankings.** For example, SVN shows a $400K average because very few postings mention it. I treat it as an outlier, not a career signal.

SQL queries: [`Project_SQL/`](Project_SQL/)

## Data

Job-postings database from [Luke Barousse's SQL course](https://lukebarousse.com/sql): postings with job titles, salaries, locations, companies and required skills, stored as a fact table (`job_postings_fact`) with company and skill dimension tables. I built this project while completing the course.

## Questions

1. What are the top-paying data analyst jobs?
2. What skills do those top-paying jobs require?
3. What skills are most in demand?
4. Which skills are associated with higher salaries?
5. Which skills are optimal to learn (high demand and high pay)?

## 1. Top-paying data analyst jobs

The top 10 remote data analyst postings with a listed salary. Query: [`1_top_paying_jobs.sql`](Project_SQL/1_top_paying_jobs.sql)

![Top paying data analyst roles](Project_SQL/Graph%20Generations/output_1.png)

- The top posting (Mantys, $650K) is almost double the next one. It's likely a mislabeled executive role or a data-entry error, so I wouldn't use it as a benchmark.
- Most of the rest are **Director or Principal** roles at companies like Meta, AT&T and SmartAsset, all above $180K.
- The top roles span finance, healthcare, social media and telecom, so high analyst pay isn't limited to one industry.

## 2. Skills required by the top-paying jobs

Joins the top-10 jobs to their required skills. Query: [`2_top_paying_job_skills.sql`](Project_SQL/2_top_paying_job_skills.sql)

![Most common skills among top-paying jobs](Project_SQL/Graph%20Generations/output_2.png)

- **SQL and Python** appear in almost every top-paying posting.
- **Tableau, Excel, Power BI and pandas** are the common supporting tools.
- The more senior roles add cloud and warehouse tools: **AWS, Azure, Snowflake**.

## 3. Most in-demand skills

Top 5 skills by number of data analyst postings. Query: [`3_top_demanded_skills.sql`](Project_SQL/3_top_demanded_skills.sql)

![Most in-demand skills](Project_SQL/Graph%20Generations/output_3.png)

| Skill | Postings |
|---|---|
| SQL | 92,628 |
| Excel | 67,031 |
| Python | 57,326 |
| Tableau | 46,554 |
| Power BI | 39,468 |

SQL and Excel are still the baseline expectation, and Python is close behind.

## 4. Highest-paying skills

Average salary by skill, for postings with a listed salary. Query: [`4_top_paying_skills.sql`](Project_SQL/4_top_paying_skills.sql)

![Highest paying skills](Project_SQL/Graph%20Generations/output_4.png)

- The top of this list (SVN at $400K, Solidity at $179K, Couchbase at about $161K) is driven by very few postings, so those averages are unstable.
- The more meaningful signal is further down: **machine-learning and data-engineering tools** such as PyTorch (about $125K), Keras (about $127K), TensorFlow (about $121K) and Kafka (about $130K) consistently pay above typical analyst tooling.

## 5. Optimal skills: demand and pay together

Skills that appear in more than 10 salaried postings, ranked by average salary. Query: [`5_optimal_skills.sql`](Project_SQL/5_optimal_skills.sql)

![Most optimal skills](Project_SQL/Graph%20Generations/output_5.png)

- **Snowflake** has the highest demand on this list (241 postings) and still averages about $112K.
- **Kafka** pays well (about $130K) but appears in only 40 postings, a niche option.
- **pandas** (90 postings, about $111K) and **Git** (74 postings, about $112K) are solid middle-ground skills.

## Takeaways

- Learn the foundation first: **SQL, Excel, Python and one BI tool**. That covers most postings.
- Then add **one cloud or warehouse tool (for example Snowflake)** and, for higher pay, ML or data-engineering tools.
- Read "average salary by skill" carefully: always check how many postings sit behind each number.

## What I'd do differently

- Add a minimum posting count to query 4 (as in query 5) so small samples don't dominate the ranking.
- Use median rather than mean salary, which is more robust to outliers like the $650K posting.

## Tools

PostgreSQL · SQL (CTEs, joins, aggregation) · VS Code · Python (pandas, matplotlib, seaborn) for charts · Git and GitHub

## Repo structure

```
sql_load/                    # create the database and load the tables
Project_SQL/                 # the five analysis queries
Project_SQL/Graph Generations/   # notebooks that chart each query's results
Advanced_SQL/                # practice queries from the course
```
