# RightJob — AI Resume Feedback System

RightJob provides automated, AI-driven feedback on resumes and cover letters to help applicants improve clarity, relevance, and ATS (Applicant Tracking System) compatibility.

Description: AI Resume Feedback System

## Table of Contents
- [Overview](#overview)
- [Features](#features)
- [Tech Stack](#tech-stack)
- [Repository Layout](#repository-layout)
- [Requirements & Setup](#requirements--setup)
- [Running Locally](#running-locally)
- [Using the App](#using-the-app)
- [AI / Model Integration](#ai--model-integration)
- [Customization and Tuning](#customization-and-tuning)
- [Contributing](#contributing)
- [License and Contact](#license-and-contact)

## Overview
RightJob analyzes resumes and cover letters to produce:
- Readability and clarity suggestions
- Keyword matching vs. a provided job description
- ATS friendliness score and remediation
- Role-specific phrasing suggestions
- Example rewrites for bullet points or summaries

The repository is primarily JavaScript, with CSS and HTML for the front end.

## Features
- Upload resume (PDF / DOCX / plain text) or paste text
- Provide target job description URL or text for tailoring
- AI-generated suggestions and scorecards
- Export improved resume text
- Simple dashboard for recent evaluations

## Tech Stack
- Frontend: JavaScript (React likely) + CSS + HTML
- Backend: Node.js / Express (if present)
- AI: OpenAI or similar language model (requires API key)
- Optional: PDF parsing libraries (pdf-parse), docx parser

## Repository Layout (example)
- client/ — frontend application (JS)
- server/ — API / processing services (JS)
- lib/ — resume parsing utilities
- docs/ — additional documentation
- public/ — static files
- README.md — this file

## Requirements & Setup

### Prerequisites
- Node.js 16+ and npm or yarn
- (Optional) An OpenAI API key or other LLM provider

### Environment variables
Create a `.env` file in the server directory with:
```
PORT=3000
OPENAI_API_KEY=your_openai_api_key_here
NODE_ENV=development
```

### Install
From repository root:
```
# frontend
cd client
npm install

# backend
cd server
npm install
```

## Running Locally
Start backend:
```
cd server
npm run dev
```
Start frontend:
```
cd client
npm start
```
Open http://localhost:3000 (or frontend default) to access the UI.

## Using the App
1. Upload a resume file or paste resume text.
2. Optionally paste the job description you want to target.
3. Submit for analysis.
4. Review the AI feedback, suggested rewrites, and ATS score.
5. Apply suggested edits and export.

## AI / Model Integration
If the app uses OpenAI or another LLM:
- Store the API key securely in environment variables.
- Throttle requests and implement input sanitization.
- Example request flow (server-side):
  - Parse input document → extract bullets and sections
  - Send targeted system + user prompt to the LLM for scoring and rewrite suggestions
  - Post-process the LLM response and return structured JSON to the frontend

Example pseudocode:
```
const prompt = `You are an expert resume reviewer. Given this resume text and job description, provide:
1) ATS score (0-100)
2) Top 5 improvements (concise)
3) Rewritten version of the professional summary and two bullets.`;

const response = await openai.responses.create({ prompt, ... });
```

## Customization and Tuning
- Customize prompts to match the tone you want (conservative, bold, concise).
- Add role-specific templates (Engineering, Marketing, Product) to produce more targeted feedback.
- Add more parsing rules for international CV formats.

## Security and Privacy
- Do not store uploaded resumes permanently unless users opt-in.
- Mask PII if required and inform users how their data is used.
- Use HTTPS for production and rotate API keys frequently.

## Contributing
- Open an issue to discuss ideas/features
- Fork and create a branch: `feature/<name>`
- Submit PR with descriptive title and tests where applicable

## License
Add or replace with your chosen license (MIT, Apache-2.0, etc.).

## Contact
Maintainer: NalanStudent — open issues for support or feature requests.
