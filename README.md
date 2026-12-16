# AI Productivity Toolkit for Job Seekers & Freshers

An AI-powered toolkit that helps freshers get a job faster using Prompt Engineering.

![Python](https://img.shields.io/badge/Python-3.10-blue)
![Google Colab](https://img.shields.io/badge/Google-Colab-orange)
![Status](https://img.shields.io/badge/Status-Completed-green)

## 1. Introduction

Every fresher wants a job, but most freshers don't know where they stand. They send the same resume to 100 companies, they copy the same HR email from Google, and they go to interviews without proper preparation.

This toolkit is built to fix that.

You paste your resume, the toolkit tells you your Skill Score, what skills you are missing, it writes a unique HR email for you, and it prepares Interview Questions from your own project.

One tool, full job preparation.

## 2. Project Motive

Freshers face 4 major problems during job search:

- **Low Skill Score:** They don't know if their resume is strong enough for a company.
- **Weak Resume:** They don't know how to write impactful resume bullets.
- **No HR Communication:** They don't know how to write a professional, unique email to HR.
- **Interview Fear:** They don't know how to prepare for interviews for their own project.

This toolkit solves all 4 problems using the power of Prompt Engineering. It does not replace skills, it saves time and guides freshers in the right direction.

**Target Users:** Final Year Students, Freshers, Job Seekers preparing for Placement.

## 3. Objectives

- To calculate Skill Score for any resume (0-100%)
- To find Missing Skills and suggest what to learn next
- To generate a Unique HR Email for each user and each company
- To generate Interview Questions & Answers based on user's own project
- To help freshers apply faster with confidence

## 4. Architecture

<pre>
User Input (Resume PDF / Paste Text + Name + Role + Skills + Company)
    |
    v
Prompt Builder (Role + Context + Instruction + Constraints)
    |
    v
AI Processing (Zero-shot / Few-shot / JSON / Classification / Skill Matching)
    |
    v
Final Output (Skill Score + Missing Skills + Unique HR Email + Interview Q&A)
</pre>

**Tools Used:**

- **Language:** Python
- **Platform:** Google Colab
- **Technique:** Prompt Engineering
- **UI:** ipywidgets (Interactive Forms)
- **Logic:** Regex, Skill Matching, JSON Output

## 5. How It Works - Full Working

### Module 1 - Resume Input

User can upload Resume PDF using Choose Files button, or paste resume text directly in Full Resume box. If upload is slow, user can click Cancel upload and paste - file is optional.

### Module 2 - Skill Score Engine

Toolkit reads resume text, checks for skills like Python, RAG, LLMs, FastAPI, Machine Learning, Data Analytics. It compares with selected Job Role (Python Developer / AI/ML Engineer / Data Analyst). Then gives Score.

If resume has more matching skills, score is high. If resume has less matching skills, score is low. Same toolkit gives different score for different resumes.

### Module 3 - Missing Skill Finder

Toolkit finds which skills are missing for that Role. Example: If you want AI/ML Engineer but you don't have Data Analytics, it will say - Learn Data Analytics to reach 95%.

### Module 4 - Unique HR Email Generator

Toolkit creates a new email every time - Not copy-paste template. It uses your Name, your Project, your Skills, and Company Name.

If you change Company, email changes. If you change Project, email changes. Every email is unique.

### Module 5 - Interview Q&A Generator

Toolkit creates Interview Questions based on your own project. If your project is about Monitoring System, questions will be about CPU Usage, Dashboard, Alerts. If your project is about RAG Agent, questions will be about Vector Database, Embeddings, LLM. So you can prepare for your own project, not general questions.

### Module 6 - Evaluation Report

Toolkit self-checks itself. It runs 6 tests - JSON valid or not, Score logic correct or not, Email unique or not. Result: EVALUATION REPORT: 6/6 TESTS PASSED.

## 6. Process Flow Chart

<pre>
START
  |
  v
Open in Colab
  |
  v
Run All Cells
  |
  v
Enter Name, Role, Skills, Company
  |
  v
Upload Resume PDF / Paste Resume Text
  |
  v
Click SUBMIT & GET SCORE + IDEAS
  |
  v
Get Skill Score + Missing Skills
  |
  v
Get Unique HR Email + Interview Q&A
  |
  v
Copy Email -> Send to HR -> Attend Interview
  |
  v
END
</pre>

## 7. How To Use

- Click Open in Colab button above
- Run all cells one by one (Play Button)
- In last cell, click Cancel upload if you don't want to upload file
- Fill Name, Role, Skills, Company, Full Resume
- Click SUBMIT & GET SCORE + IDEAS Green Button
- Copy your Score, Email, Interview Q&A

## 8. Example - Common Fresher

**Input:**

- Name: Priya, Role: Python Developer, Company: TCS
- Skills: Python, NLP, Prompt Engineering
- Project: College Lab Monitoring System - Monitored CPU usage, memory usage, running applications, built dashboard with alerts

**Output:**

- Skill Score: 65%
- Missing Skills: Data Analytics, FastAPI - Learn these to reach 90%+
- HR Email: Unique email for TCS mentioning Lab Monitoring Project, Python and NLP skills
- Interview Q&A: Questions on How do you monitor CPU usage? How did you build dashboard? How do alerts work? With answers

This is just one example. If you change Name, Role, Skills, Company, Project - Full output changes.

## 9. Who Can Use This?

- Final Year Students preparing for Placement
- Freshers who don't know how to write HR Email
- Job Seekers who want to check their Resume Score
- Students with any project - Monitoring System, RAG, Deepfake, IoT, Web App - Any project works
- Students applying for Python Developer, AI/ML Engineer, Data Analyst, Software Engineer roles

## 10. Project Links

- **Colab:** Click Open in Colab button above
- **GitHub:** https://github.com/suganthenp-debug/ai-productivity-toolkit-job-seekers

## 11. Author

**Suganthen P** - B.Tech AI & ML, Vels University, Chennai.