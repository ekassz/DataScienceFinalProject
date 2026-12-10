# Data Science Foundations Final Project

**Authors:** Zainab Adib, Emili Robles, Salma Emjaheed, and Boxiong Wang

## Project Overview

This project examines whether students’ engagement with AI and the AI exposure of their intended careers are associated with career anxiety. We use survey data from 3,156 students at five universities in Bangladesh. Students’ AI engagement is measured through self-reported AI knowledge, and intended careers are matched to standardized occupations to assign an AI Occupational Exposure (AIOE) score. We also collected 678 public Instagram and Facebook posts from university clubs to identify visible AI-related activity.

Our analysis estimates OLS models with robust standard errors and uses ordered logit and probit models as robustness checks. The results suggest that higher AIOE and higher AI knowledge are associated with lower career anxiety, while more pessimistic views about AI replacing jobs are associated with greater anxiety. These are associations, not causal effects.

### Research Questions

- Is students’ engagement with AI associated with their anxiety about future careers?
- Is higher AI Occupational Exposure associated with greater career anxiety?

**Initial hypothesis:** Students with higher AIOE and greater AI use will report more anxiety about their future careers.

## Data

The primary survey dataset, contributed by Islam et al. (2026) and available from [Mendeley Data](https://data.mendeley.com/datasets/r3xh8sd764/3), contains responses from students at Daffodil International University, Jahangirnagar University, American International University-Bangladesh, the University of Dhaka, and Chittagong University of Engineering and Technology. It includes measures of AI knowledge and use, perceptions of AI’s effects on careers, and self-reported career anxiety.

See the [`Data/`](Data/) folder for project data sources. The [`aioe_anxiety/`](aioe_anxiety/) folder contains the additional data and work used in the AIOE analysis.

## Data Collection

### Social Media Posts

We used the [SocialCrawl API](https://www.socialcrawl.dev/) to collect public posts from university club Instagram and Facebook accounts. A classifier flags posts that mention AI and appear to promote an event, allowing us to compare visible AI-related activity across clubs and universities. Collection and classification code is in [`social_media_AI_events_collection/`](social_media_AI_events_collection/).

Sources for the university club pages:

- [Daffodil University Clubs](https://clubs.daffodilvarsity.edu.bd/)
- [American International University-Bangladesh Clubs](https://www.aiub.edu/oncampus/clubs)
- [Dhaka University Clubs](https://www.du.ac.bd/students/StudentOrganization)
- [Jahangirnagar University Clubs](https://juniv.edu/)
- [University of Chittagong Clubs](https://cu.ac.bd/student-organizations-and-clubs/)

### University Information

The [`webScraper.ipynb`](webScraper.ipynb) notebook collects university sector and founding-year information from Wikipedia for use alongside the survey and social media data.

## Analysis and Code

The analysis files are organized by task:

- **Explore the survey:** [`01_data_visualization.ipynb`](01_data_visualization.ipynb) cleans and summarizes the survey data and creates visualizations of AI knowledge, career paths, AI-tool use, and career anxiety.
- **Estimate regression models:** [`Regression.ipynb`](Regression.ipynb) analyzes the relationship between AI knowledge, AIOE, and career anxiety using OLS, with ordered logit and probit robustness checks and marginal effects.
- **Match careers to AIOE scores:** [`aioe.ipynb`](aioe_anxiety/aioe.ipynb) matches students’ free-text career goals to standardized occupations and assigns AIOE scores.
- **Analyze AIOE results:** [`stat_result.Rmd`](aioe_anxiety/stat_result.Rmd) estimates regression models relating AIOE and AI-related perceptions to career anxiety.

Generated figures and tables are saved in [`outputs/`](outputs/).
