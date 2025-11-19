# Hoor--Career
FULL PROMPT — OQ CAREER WEBSITE (FRONTEND + BACKEND + AI FEATURES)

Prompt Start:

Create a complete prototype (frontend + backend architecture) for a website called “OQ Career”, focusing ONLY on the Career section of the company.
The website must include modern UI/UX, a clean and professional design, and AI-powered components.

Website Purpose

A smart, AI-enhanced career portal for job seekers to explore opportunities at OQ.
 FRONTEND REQUIREMENTS

Build a modern responsive website with:

A header with logo OQ Career

A hero section with a bold call-to-action:
“Shape Your Future with OQ — Smart AI-Powered Career Experience”

Clean UI using TailwindCSS (or modern components)

Use React, Next.js, or a similar framework

FEATURE 1 — AI Job Seeker Chatbot

Add a dedicated chatbot on the right bottom corner:

Floating chat widget

The bot name: OQ Career Assistant

Bot functions:

Answer job seeker questions

Recommend best jobs

Give application steps

Explain interview process

Guide international & Omani applicants*

Backend:

Use OpenAI/GPT API for chatbot responses

Add intents: job search, application help, CV guidance

FEATURE 2 — AI CV Upload + Fit Quiz

Add a section titled: “Upload Your CV & Take the Fit Quiz”

Components:

Upload CV (PDF, DOCX)

Dropdown: Select a department or team
Example: Engineering, HR, IT, Finance, Operations, etc.

After uploading, show a button:
“Start Fit Assessment Quiz”

Quiz Requirements:

5–7 dynamic questions based on the department selected

AI analyzes the answers

Output:

Fit Score (%)

Strengths

Weaknesses

Suggested roles

Whether the candidate is suitable (Yes/No)*

Backend:

CV extraction using Python FastAPI + LangChain

Quiz scoring using an AI model

Return results to frontend in JSON

FEATURE 3 — Application Type Selector (Omani / International)

Add a dedicated section on the page:

Apply Based on Your Status

Two separate cards:

1️⃣ Omani Citizens
Fields:

Full name

ID number

City

Phone number

CV upload

Preferred department

2️⃣ International Applicants
Fields:

Full name

Passport number

Country

Email

CV upload

Preferred department

Backend:

Two different endpoints:
/apply/omani
/apply/international

Store applications separately in database.
 FEATURE 4 — AI Video Interview Practice Tool

Add a full page or popup titled:

AI Video Interview Practice Tool

Features:

Record a 30–60 second video using webcam

Upload to AI backend

AI analysis must evaluate:

Confidence

Communication

Clarity

Tone

Eye contact

Professionalism

Output detailed insights + improvement tips

Backend:

Python FastAPI server

Use Whisper for speech analysis

Use OpenAI Vision for confidence/tone analysis

Return a structured evaluation

Frontend:

Use MediaRecorder API

Show recording timer

Display AI feedback on screen

BACKEND REQUIREMENTS

Use Node.js, Python FastAPI, or Django for backend.

Backend must include:

Authentication for admin page

Endpoints:

/api/chatbot

/api/upload-cv

/api/quiz

/api/apply/omani

/api/apply/international

/api/video-analyze

Database (PostgreSQL or MongoDB)

job_applications

CV uploads

quiz_scores

video_analysis_results

 EXTRA REQUIREMENTS

Design must look like an official corporate career portal

Include animations and icons for a professional feel

Include footer with:
About OQ | Career Portal | Contact HR

DELIVERABLES

The final output must include:

Homepage prototype

Career page with AI features

CV upload + quiz workflows

Video interview tool

Backend architecture diagram

All API endpoints

Sample UI components

Mock data + dummy text
