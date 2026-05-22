#  Job Matching System using n8n and Generative AI

[![n8n](https://img.shields.io/badge/n8n-Workflow-orange?logo=n8n)](https://n8n.io/)
[![Groq](https://img.shields.io/badge/LLM-Groq-blue)](https://groq.com/)
[![Google Sheets](https://img.shields.io/badge/Google%20Sheets-Integrated-green?logo=google-sheets)](https://sheets.google.com/)
[![Gmail](https://img.shields.io/badge/Gmail-Automated-red?logo=gmail)](https://gmail.com/)

## Overview

An **AI-powered ATS Resume Analysis & Job Matching Automation System** built using **n8n** and **Generative AI (Groq LLM)**.

The workflow accepts a candidate's resume (PDF) and a job posting URL, automatically extracts the job description, analyzes resume compatibility, identifies skill gaps, calculates an ATS match score, generates a personalized cover letter, logs results to Google Sheets, and sends an automated email report — all in one pipeline.

---

## Features

| Feature | Description |
|---|---|
| **Job Description Extraction** | Fetches and parses job posting HTML via HTTP Request |
| **Resume PDF Parsing** | Extracts text from uploaded resume PDF |
| **ATS Match Score** | Calculates compatibility score between resume and JD |
| **Skill Gap Detection** | Identifies missing skills required for the role |
| **Resume Improvement Suggestions** | AI-generated tips to optimize the resume |
| **AI Cover Letter Generation** | Creates a personalized, role-specific cover letter |
| **Google Sheets Integration** | Logs all results automatically to a spreadsheet |
| **Automated Email Reports** | Sends formatted job match reports via Gmail |
| **End-to-End n8n Automation** | Fully automated, no manual intervention needed |

---

##  Workflow Architecture

![n8n Workflow Diagram](screenshots/workflow.png)

### Step-by-Step Flow:



---

## AI Agents Used

### 1. JD Analyzer Agent
- Extracts structured job information from raw HTML
- Parses: **Job Title, Required Skills, Responsibilities, Experience, Location**
- Uses Groq LLM with Structured Output Parser

### 2. Resume Analyzer Agent
- Performs ATS-style resume analysis
- Calculates **ATS Match Score (0–100)**
- Detects **Skill Gaps** between resume and JD
- Generates **Resume Improvement Suggestions**
- Uses Groq LLM with Structured Output Parser

### 3. Cover Letter Agent
- Generates a **personalized, role-specific cover letter**
- Tailored to the candidate's background and the job requirements
- Uses Groq LLM (Chat Model)

---

##  Results & Output

###  Email Report
Automated email delivered to the candidate with full job match analysis:

![Email Result](screenshots/Email_result.png)

###  Google Sheets Log
All results are automatically logged to a Google Sheets spreadsheet:

![Google Sheets Result](screenshots/Excel_result.png)

---

##  Tech Stack

| Technology | Purpose |
|---|---|
| **n8n** | Workflow automation platform |
| **Groq LLM** | AI inference engine (fast & free) |
| **Google Sheets API** | Result logging and storage |
| **Gmail API** | Automated email delivery |
| **JavaScript** | HTML cleaning and data processing |
| **n8n Form Trigger** | User input collection |

---

##  Setup & Installation

### Prerequisites
- [n8n](https://n8n.io/) (self-hosted or cloud)
- [Groq API Key](https://console.groq.com/) (free tier available)
- Google Cloud credentials (Sheets + Gmail APIs enabled)

### Steps

1. **Clone this repository**
   ```bash
   git clone https://github.com/arunkumareswari/Job-Matching-System-using-n8n-and-Generative-AI.git
   ```

2. **Import the workflow**
   - Open your n8n instance
   - Go to **Workflows → Import**
   - Upload `workflow/job-analyzer-ai.json`

3. **Configure credentials in n8n**
   - Add **Groq API** credential
   - Add **Google Sheets OAuth2** credential
   - Add **Gmail OAuth2** credential

4. **Set up Google Sheet**
   - Create a new Google Sheet
   - Add columns: `Name`, `Email`, `Company`, `Job Title`, `Match Score`, `Skill Gaps`, `Resume Improvement`, `Cover Letter`, `Date`
   - Copy the Sheet ID and paste it in the **Append Row** node

5. **Activate the workflow** and access the form URL from the **Form Trigger** node

---