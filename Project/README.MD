# Overview

This project explores the data job market with a primary focus on data analyst positions. Driven by the goal of gaining clearer insight into industry hiring trends, the analysis examines the highest-paying and most demanded skills to identify optimal career opportunities in data analytics.

Using the dataset by [Luke Barousse](https://lukebarousse.com/python), which covers job titles, salaries, locations, and required technical skills. 

# The Questions

Key Questions Explored:

1. Which skills are most in-demand across the top 3 data roles?
2. How are in-demand skills trending over time for Data Analysts?
3. How do salaries vary across Data Analyst roles and skills?
4. Which skills are most optimal for Data Analysts, combining high demand with high paying?

# Tools 

- **Python:** The core programming language behind the analysis for processing data and uncovering key insights.
  - **Pandas:** Used for data cleaning, manipulation, and aggregation.
  - **Matplotlib:** Used for foundational charting and layout control.
  - **Seaborn:** Used for clean statistical styling and color palettes in more refined visualizations.
- **Jupyter Notebooks:** Used to run Python cells interactively alongside notes, outputs, and analytical commentary.
- **Visual Studio Code:** My primary editor for writing, running, and organizing notebooks and project files.
- **Git & GitHub:** Used for version control, tracking changes, and publishing the code and analysis.

# Data Preparation

This section needs to be applied to ensure data quality, consistency, and readiness for analysis.

## Import & Loading Data

I begin by importing the required libraries and loading the dataset, then perform initial data cleaning to ensure accuracy and consistency.

```python
# Importing Libraries
import ast
import pandas as pd
import seaborn as sns
from datasets import load_dataset
import matplotlib.pyplot as plt 

# Loading Data
dataset = load_dataset('lukebarousse/data_jobs')
df = dataset['train'].to_pandas()

# Data Cleaning
df['job_posted_date'] = pd.to_datetime(df['job_posted_date'])
df['job_skills'] = df['job_skills'].apply(lambda x: ast.literal_eval(x) if pd.notna(x) else x)
```

# The Analysis

The analysis is organized across separate Jupyter notebooks, each targeting a distinct aspect of the job market. Here is my approach to each question:

## 1. Which skills are most in-demand across the top 3 data roles?

To identify the most in-demand skills for the top 3 data roles, I filtered the dataset for the 3 most common job titles and extracted the top 5 skills required for each. This analysis highlights the leading roles alongside their core skill requirements, clarifying which technical skills to prioritize based on a target career path.

Explore the full code and step-by-step analysis: [Skills_Demand](1_skills_demand.ipynb)

### Visualize Data

```python
fig, ax = plt.subplots(len(job_titles), 1)

for i, job_title in enumerate(job_titles):
    df_plot = df_skills_percentage[df_skills_percentage['job_title_short'] == job_title].head(5)
    sns.barplot(data=df_plot, x='skill_percent', y='job_skills', ax=ax[i], hue='skill_count', palette='inferno')

plt.show()
```

### Results

![Likelihood of Skills Required for Top 3 Data Roles](images\skill_demand_top_3_data_roles.png)


### Insights:

- **Universal Core Competencies:** SQL and Python consistently rank among the most frequently required skills across all three roles, establishing them as foundational pillars for careers in data.
- **Reporting & BI Orientation for Data Analysts:** Alongside SQL and Python, Data Analyst postings place strong emphasis on spreadsheet software and business intelligence platforms to support dashboarding and stakeholder reporting.
- **Domain-Specific Tooling for Engineering and Science Roles:** Beyond the shared core, Data Engineer requirements shift toward cloud infrastructure and distributed data processing, whereas Data Scientist postings lean more heavily into statistical programming and analytical modeling tools.


## 2. How are in-demand skills trending over time for Data Analysts?

To examine how skill demand for Data Analysts trended throughout 2023, I filtered the dataset for Data Analyst roles and grouped skill occurrences by the month of job postings. This yielded the top 5 skills per month, illustrating how skill popularity shifted across the year.

Explore the full code and step-by-step analysis: [Skills_Trend](2_skills_trend.ipynb)

### Visualize Data

```python
from matplotlib.ticker import PercentFormatter

df_plot = df_DA_percent.iloc[:, :5]
sns.lineplot(data=df_plot, dashes=False, legend='full', palette='tab10')

plt.gca().yaxis.set_major_formatter(PercentFormatter(decimals=0))

plt.show()
```

### Results

![Trending Top Skills for Data Analysts](images\skill_trend_data_analyst.png)


### Insights:

- **Consistent Dominance of SQL:** SQL remains the leading skill across every month of the year, staying well ahead of all other tools despite a gradual easing in the second half.
- **Tight Competition Between Excel and Python:** Excel and Python run closely behind SQL throughout the year, trading momentum late in the year as Python finishes slightly ahead.
- **Steady BI Tool Presence:** Tableau and Power BI maintain relatively stable demand across all months, reinforcing their role as complementary visualization tools alongside core querying and analysis skills.


## 3. How do salaries vary across Data Analyst roles and skills?

To evaluate salary across roles and skills, I narrowed the dataset to analyzed median salaries. I started by examining salary distributions across core data roles, such as Data Scientist, Data Engineer, and Data Analyst to establish a baseline of how salary differs across positions.

Explore the full code and step-by-step analysis: [Salaries_Data_Analyst](3_salaries_data_analyst.ipynb)

#### Visualize Data

```python
sns.boxplot(data=df_top5, x='salary_year_avg', y='job_title_short', order=job_order)

ticks_x = plt.FuncFormatter(lambda y, pos: f'${int(y/1000)}K')
plt.gca().xaxis.set_major_formatter(ticks_x)
plt.show()
```

#### Results

![Salary for Top Data Jobs](images\salary_data_jobs.png)


#### Insights:

- **Seniority Drives Higher Pay:** Senior Data Scientist and Senior Data Engineer command higher median salaries than their non-senior counterparts, with Senior Data Scientist sitting near the top of the distribution.
- **Data Analyst Baseline vs. Technical Roles:** Data Analyst has the lowest median salary among the five roles shown, trailing Data Engineer and Data Scientist, though upper outliers still reach well past $200K–$600K.


### Highest-Paying & Most In-Demand Skills for Data Analysts

Focusing specifically on Data Analyst positions, I examined both the highest-paid skills and the most frequently requested skills, visualizing the contrast with two bar charts.

#### Visualize Data

```python
fig, ax = plt.subplots(2, 1)

sns.barplot(data=df_DA_top_pay, x='median', y=df_DA_top_pay.index, hue='median', ax=ax[0], palette='crest')

sns.barplot(data=df_DA_skills, x='median', y=df_DA_skills.index, hue='median', ax=ax[1], palette='plasma')

plt.show()
```

#### Results

![Highest-Paying & Most In-Demand Skills for Data Analysts](images\highest-paying_and_most_demanded_skills_data_analyst.png)


#### Insights:

1. **High Pay vs. High Demand Trade-Off:** The highest-paying skills (`svn`, `solidity`, `dplyr`, `terraform`) are specialized or niche tools that sit well above most core analytics skills in median salary, whereas the most in-demand skills (`python`, `tableau`, `r`, `sql`, `excel`) cluster in a more moderate salary band.
2. **Outlier Spike on `svn`:** `svn` stands out sharply at around $400K median salary, which is more than double the next highest skill (`solidity` near $180K).
3. **Core Tooling Cluster:** High-demand foundational skills such as `python`, `tableau`, `sql`, and `excel` offer broad job market accessibility with solid, consistent median salary rather than extreme salary peaks.


## 4. Which skills are most optimal for Data Analysts, combining high demand with high paying?

To find the most optimal skills to learn, I measured each skill's share of job postings (demand) and its median salary (pay). Comparing the two makes it easy to spot skills that are both highly paid and in high demand.

Explore the full code and step-by-step analysis: [Most_Optimal_Skills](4_most_optimal_skills_data_analyst.ipynb)

#### Visualize Data

```python
import matplotlib.pyplot as plt 
from adjustText import adjust_text

plt.scatter(df_DA_skills_high_demand['skill_percent'], df_DA_skills_high_demand['median_salary'])

plt.show()
```

#### Results

![Most Optimal Skills](images\most_optimal_skills.png)


#### Insights:

- **SQL leads in demand, while Excel is widely required but lower-paid.** SQL appears in the largest share of job postings by a clear margin, with a solid median salary, making it the essential foundation for data analysts. Excel is also highly demanded, yet its median salary sits well below most other widely used skills.

- **Cloud and enterprise database tools pay the most but are niche.** Skills such as AWS, Azure, and Oracle offer some of the highest median salaries, yet they appear in only a small share of postings, suggesting they are specialized skills that reward depth rather than breadth.

- **Python and Tableau offer the best balance of pay and demand.** Both combine strong demand with high compensation, placing them among the most optimal skills to learn after mastering SQL. In contrast, Word and PowerPoint rank lowest on both dimensions.


### Visualizing Based on Techonologies Category

To further illustrate the distribution of skills across technology types, the graph was enhanced with color-coded labels corresponding to each technology category (e.g., Programming: Python).

#### Visualize Data

```python
sns.scatterplot(
    data=df_DA_skills_tech_high_demand,
    x='skill_percent',
    y='median_salary',
    hue='technology'
)

from matplotlib.ticker import PercentFormatter

plt.show()
```

#### Results

![Most Optimal Skills Categorized](images\most_optimal_skills_categorized.png)


#### Insights:

1. **Programming skills lead in demand, while analyst tools vary widely in salary.** SQL, a programming skill, appears in the largest share of job postings by a clear margin, making it the essential foundation for data analysts. Among analyst tools, pay differs considerably, Excel is highly demanded but offers a relatively low median salary, whereas Tableau stands out with both strong demand and high salary.

2. **Cloud and database technologies pay the most but remain niche.** Cloud skills such as AWS, Azure, and Oracle, along with databases like SQL Server, offer high median salaries yet appear in only a small share of postings, suggesting they are specialized skills that reward depth rather than breadth.


# Insights

- SQL and Python rank among the most requested skills across all top 3 data roles, making them the core foundation for data careers, while each role adds its own specialization: BI tools for analysts, cloud and distributed processing for engineers, and statistical modeling for scientists.
- SQL remains the leading skill in every month of the year, with Excel and Python competing closely behind it. Tableau and Power BI holding steady as complementary tools.
- Seniority drives higher pay, and Data Analyst has the lowest median salary among the roles compared, while the highest-paying skills are niche tools and the most in-demand skills sit in a more moderate salary range.
- SQL leads in demand and Python and Tableau offer the best balance of demand and pay, whereas cloud and database skills pay well but remain niche.

# Challenges

This project presented several challenges, but each one offered a valuable learning opportunity:
- Data Quality Issues: Addressing missing or inconsistent entries demanded careful attention and thorough cleaning methods to preserve the reliability of the analysis.
- Effective Data Visualization: Translating complex datasets into clear visuals was difficult, yet essential for communicating insights in a compelling and easily understandable way.
- Balancing Breadth and Depth: Determining how far to explore each analysis, while still maintaining a wide view of the overall job market, required continual judgment to achieve thorough coverage without getting lost in the details.