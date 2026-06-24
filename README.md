Smart Resume Analyser

Overview

Smart Resume Analyser is a web-based application developed using Python, Streamlit, MySQL, XAMPP, and Natural Language Processing (NLP) techniques. The system automates resume analysis by extracting candidate information, identifying technical skills, predicting suitable career domains, generating skill recommendations, suggesting certification courses, and calculating a resume score.

The project is designed to assist students and job seekers in improving their resumes while reducing the manual effort involved in resume evaluation and screening.

---
Problem Statement

Traditional resume screening is a time-consuming and manual process. Recruiters often need to review hundreds of resumes, making it difficult to identify suitable candidates efficiently. Candidates also receive limited feedback regarding the quality of their resumes and missing skills.

The Smart Resume Analyser addresses these challenges by automating resume analysis and providing personalized recommendations for skill enhancement and career development.

---
Objectives

* To automate resume analysis and evaluation.
* To extract candidate information from uploaded resumes.
* To identify technical skills present in resumes.
* To predict suitable professional domains.
* To recommend additional skills for career growth.
* To suggest relevant certification courses.
* To calculate a resume score based on resume content.
* To maintain records and analytics through an Admin Dashboard.

---

Features

* Resume Upload and Analysis
* Resume Parsing using PyResParser
* Candidate Information Extraction
* Technical Skill Identification
* Career Domain Prediction
* Skill Recommendation System
* Course Recommendation Module
* Resume Score Calculation
* Resume Improvement Suggestions
* Admin Dashboard
* Analytics and Reports
* MySQL Database Integration

---

Project Workflow

1. User uploads a PDF resume.
2. Resume text is extracted and parsed.
3. Candidate details and skills are identified.
4. The system predicts a suitable career domain.
5. Recommended skills are generated.
6. Relevant certification courses are suggested.
7. Resume quality is evaluated and scored.
8. Analysis results are stored in the database.
9. Admin users can view reports and analytics.

---

Technologies Used

Frontend

* Streamlit

Backend

* Python

Database

* MySQL

Server Environment

* XAMPP

NLP & Resume Parsing

* PyResParser
* SpaCy
* NLTK
* PDFMiner3

Data Processing & Visualization

* Pandas
* Plotly

 Additional Libraries

* Streamlit Tags
* Pillow
* PyMySQL

---

 Supported Domains

The system currently provides recommendations for:

* Data Science
* Web Development
* Android Development
* iOS Development
* UI/UX Development

---

 Resume Score Criteria

The resume score is calculated based on the presence of important resume sections:

| Section      | Marks |
| ------------ | ----- |
| Objective    | 20    |
| Declaration  | 20    |
| Achievements | 20    |
| Projects     | 20    |

**Maximum Score: 80**

---

System Modules

User Module

* Upload Resume
* Resume Analysis
* Skill Identification
* Domain Prediction
* Course Recommendation
* Resume Scoring
 
 Admin Module

* View Candidate Records
* Download Reports
* Analyze User Data
* View Graphical Statistics

---

 Project Structure

```text
Smart-Resume-Analyser/
│
├── App.py
├── Courses.py
├── requirements.txt
├── README.md
├── .gitignore
│
├── Logo/
│   ├── SRA_Logo.jpg
│ 
│
├── Sample_Resumes/
   ├── Data_Science_Resume.pdf
   ├── Web_Developer_Resume.pdf
   ├── Android_Developer_Resume.pdf
   └── Low_Score_Resume.pdf

```

Screenshots :
Project screenshots and output screens are available in:

`Screenshots/Smart_Resume_Analyser_Screenshots.pdf`

Installation


Install Required Packages

```bash
pip install -r requirements.txt
```

Download SpaCy Model

```bash
python -m spacy download en_core_web_sm
```

Start MySQL Using XAMPP

1. Open XAMPP Control Panel.
2. Start Apache Server.
3. Start MySQL Server.

Run the Application

```bash
streamlit run App.py
```

Sample Outputs

The system generates:

* Candidate Information
* Skills Analysis
* Career Domain Prediction
* Skill Recommendations
* Course Recommendations
* Resume Score
* Resume Improvement Suggestions
* Admin Analytics Dashboard

 Future Scope:

* AI-Based Resume Ranking
* ATS Compatibility Analysis
* Real-Time Job Recommendations
* Cloud Deployment
* Multi-Language Resume Analysis
* LinkedIn Integration
* Advanced Skill Gap Analysis



Learning Outcomes:

This project helped in understanding:

* Natural Language Processing (NLP)
* Resume Parsing Techniques
* Database Management
* Streamlit Web Application Development
* Data Visualization
* Software Testing
* Python Application Development
* Recommendation Systems



Academic Information:

Project Title: Smart Resume Analyser

Course: Master of Computer Applications (MCA)

Semester: II

Project Type: Mini Project (1B)

Academic Year: 2025–2026

Technologies Used: Python, Streamlit, MySQL, XAMPP, NLP, PyResParser


Conclusion:

The Smart Resume Analyser successfully demonstrates the practical implementation of resume parsing, skill extraction, recommendation systems, and database integration. The project provides an effective solution for resume evaluation while helping candidates improve their profiles through personalized recommendations and analytics.


Developed as part of the MCA Semester II Mini Project (1B).
