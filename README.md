### Data Science Foundations Final Project

#### By: Zainab Adib, Emili Robles, Salma Emjaheed, Boxiong Wang

### Introduction
Artificial intelligence (AI) has quickly become part of everyday life in higher 
education, with students using it to study, write, and solve problems. While these
tools can support learning, they are also changing the job market that graduates 
are preparing to enter, raising uncertainty about which careers will remain 
secure. This uncertainty can lead to career anxiety, or worry about future 
employment and professional prospects. Understanding how students' use of AI
relates to these feelings is important for universities that want to prepare their
students for an AI-driven workplace while supporting their well-being. This 
project therefore explores the relationship between the use of AI and career
anxiety among students in higher education.

#### Data Description

The dataset we are using is from Mendeley Data contributed by Islam et al., 2026. 
This dataset contains survey responses from 3,156 students across five Bangladeshi
universities (Daffodil International University, Jahangirnagar University, 
American International University-Bangladesh, University of Dhaka, and Chittagong
University of Engineering and Technology). It captures students' knowledge and use
of AI tools, how much they see AI as a threat to their desired careers, and their
self-reported career anxiety. The data can support research on career anxiety, 
labor market trends, and human-AI interaction.

#### Additional Data collection 

We are building a classifier from using an API (SocialCrawl) and web scraping tool to parse through data in the following Universities:

- Daffodil International University                      
- American International University-Bangladesh            
- University of Dhaka                                     
- Jahangirnagar University                                
- Chittagong University of Engineering and Technology

#### Classifier and web-scraped data

We use the [SocialCrawl](https://www.socialcrawl.dev/) API to collect public
posts from university club Instagram and Facebook accounts. Our classifier flags posts that
mention AI and appear to promote an event, allowing us to compare the visible
promotion of AI-related events across clubs and universities.

When building our classifier we wanted to focus on 2 keys events:
- **AI Posts:** We categorized this into posts that included words such as: 
    - "ai", "a.i.", "artificial intelligence", "machine learning", "generative ai", "genai", "chatgpt", "gemini", "claude", "llm", "deep learning", "neural network", "data science", "prompt engineering"
- **Event Post:** We categorized this into posts that included words such as:
    - "event", "seminar", "workshop", "conference", "symposium", "webinar",
    "talk", "meetup", "bootcamp", "hackathon", "summit", "masterclass",
    "competition", "register", "join us"

After classfying these 2 keys, we wanted to record whether or not they were AI-related events for each club at each university. This helped as create additional context to answer the question: Do universities with less AI-related events also report higher AI-related career anxiety among students?

We can then compare the number and share of collected posts classified as AI-event promotions with the survey's university-level career-anxiety results. This is exploratory evidence of an association, not proof that lower university AI engagement causes greater student anxiety. Counts represent classified posts rather than confirmed, unique events, and reflect only the club accounts and posts captured by the scrape and classifier.

We specifically focused on promotions through Instagram and Facebook club accounts, including:
- [Daffodil University Clubs](https://clubs.daffodilvarsity.edu.bd/)
- [American International University-Bangladesh](https://www.aiub.edu/oncampus/clubs)
- [Dhaka University](https://www.du.ac.bd/students/StudentOrganization)
- [Jahangirnagar University](https://juniv.edu/)
- [University of Chittagong](https://cu.ac.bd/student-organizations-and-clubs/)
    
#### Research Question
How, and to what extent, is the use of AI in higher education correlated with
students’career anxiety, and does this relationship differ across fields of study?

### Results and Findings

