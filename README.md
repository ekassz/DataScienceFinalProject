# Career Anxiety, AI Occupational Exposure, and AI Knowledge among University Students in Bangladesh

**Authors:** Zainab Adib, Emili Robles, Salma Emjaheed, and Boxiong Wang

## Project Overview

Artificial intelligence (AI) has quickly become part of everyday life in higher education, with students using it to study, write, and solve problems. While these tools can support learning, they are also changing the job market that graduates are preparing to enter, raising uncertainty about which careers will remain secure. This uncertainty can lead to career anxiety, or worry about future employment and professional prospects. Understanding how students' use of AI relates to these feelings is important for universities that want to prepare their students for an AI-driven workplace while supporting their well-being. This project therefore explores the relationship between the use of AI and career anxiety among students in higher education.

### Research Questions

- Is students’ engagement with AI associated with their anxiety about future careers?
- Is higher AI Occupational Exposure associated with greater career anxiety?

**Initial hypothesis:** Students with higher AIOE and greater AI use will report more anxiety about their future careers.

## Data

The dataset we are using is from Mendeley Data contributed by Islam et al., 2026. This dataset contains survey responses from 3,156 students across five Bangladeshi universities (Daffodil International University, Jahangirnagar University, American International University-Bangladesh, University of Dhaka, and Chittagong University of Engineering and Technology). It captures students' knowledge and use of AI tools, how much they see AI as a threat to their desired careers, and their self-reported career anxiety. The data can support research on career anxiety, labor market trends, and human-AI interaction.

See the [`Data/`](Data/) folder for project data sources. The [`aioe_anxiety/`](aioe_anxiety/) folder contains the additional data and work used in the AIOE analysis.

## Data Collection

### Social Media Data

We used the [SocialCrawl API](https://www.socialcrawl.dev/) to collect public posts from university club Instagram and Facebook accounts. A classifier flags posts that mention AI and appear to promote an event, allowing us to compare visible AI-related activity across clubs and universities. Collection and classification code is in [`social_media_AI_events_collection/`](social_media_AI_events_collection/).

Sources for the university club pages:

- [Daffodil University Clubs](https://clubs.daffodilvarsity.edu.bd/)
- [American International University-Bangladesh Clubs](https://www.aiub.edu/oncampus/clubs)
- [Dhaka University Clubs](https://www.du.ac.bd/students/StudentOrganization)
- [Jahangirnagar University Clubs](https://juniv.edu/)
- [University of Chittagong Clubs](https://cu.ac.bd/student-organizations-and-clubs/)

### University-Specific Information

The [`webScraper.ipynb`](Code/webScraper.ipynb) notebook collects university sector and founding-year information from Wikipedia for use alongside the survey and social media data.

## Analysis and Code

The analysis files are organized by task:

- **Explore the survey:** [`01_data_visualization.ipynb`](Code/01_data_visualization.ipynb) cleans and summarizes the survey data and creates visualizations of AI knowledge, career paths, AI-tool use, and career anxiety.
- **Estimate regression models:** [`Regression.ipynb`](Code/Regression.ipynb) analyzes the relationship between AI knowledge, AIOE, and career anxiety using OLS, with ordered logit and probit robustness checks and marginal effects.
- **Match careers to AIOE scores:** [`aioe.ipynb`](aioe_anxiety/aioe.ipynb) matches students’ free-text career goals to standardized occupations and assigns AIOE scores.
- **Analyze AIOE results:** [`stat_result.Rmd`](aioe_anxiety/stat_result.Rmd) estimates regression models relating AIOE and AI-related perceptions to career anxiety.

Generated figures and tables are saved in [`outputs/`](outputs/).
