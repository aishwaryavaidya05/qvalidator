# QValidator: JEE/NEET Question Error Verifier - Faculty Assistant

A system that reviews student error reports on JEE/NEET questions, proposes small corrections, and presents them to faculty for approval.

This project was built as an assignment for the Acadza AI internship round.

**Live application:** [qvalidator.vercel.app](https://qvalidator.vercel.app/)

> **Note:** This is a prototype built in one day. The user interface is therefore kept simple, with the focus on the triage logic, the safety checks and the core review workflow.

## Table of Contents

- [Problem Statement](#problem-statement)
- [What the Project Does](#what-the-project-does)
- [Features](#features)
- [Designed for a Faculty Member at 10 PM](#designed-for-a-faculty-member-at-10-pm)
- [Tech Stack](#tech-stack)
- [Methodology](#methodology)
- [Results](#results)
- [Project Structure](#project-structure)
- [Setup and Usage](#setup-and-usage)
- [Deployment](#deployment)
- [Limitations](#limitations)
- [Future Scope](#future-scope)

## Problem Statement

Students report errors in questions using free text, such as a wrong answer key, a missing option or a missing figure. Many reports are incorrect or unclear, while some point to real defects. Reviewing each report manually takes time, and a defective question continues to affect students until it is corrected.

## What the Project Does

The project has two main parts.

1. **Triage engine.** It reads each report, examines the related question, and produces:
   - a verdict (for example, `defect`, `no_error` or `app_issue`)
   - a repair type, if the question is defective
   - a small proposed edit, where a safe edit is possible
   - a confidence score and supporting evidence
   - a short reply to the student
   - a route: `auto_apply`, `faculty_review` or `no_change`
2. **Faculty review console.** A web application where faculty can inspect each case, compare the question before and after the change, and approve, edit or reject the proposal.

The route `auto_apply` means that a proposal has passed the safety checks. The console still requires a human action before recording it as approved.

## Features

### Triage Engine

- **Independent solving:** The model solves each question twice without seeing the stored answer key or the student's comment.
- **Rule-based audit:** Code checks for blank or repeated options, invalid answer keys, raw LaTeX, exam tags, missing figures, missing solutions and duplicate or missing question IDs.
- **Safety guards:** Invalid verdicts, edits outside the permitted fields, and edits whose target text does not match exactly once are rejected.
- **Strict rule for answer keys:** A key change is marked `auto_apply` only if both independent solutions agree with each other and differ from the stored key.
- **Prompt injection handling:** The student comment is treated as untrusted text. Comments matching known instruction patterns cannot be routed to `auto_apply`.
- **Student replies:** Short replies in the student's language (English or Hinglish). For defects that need faculty review, a standard acknowledgement is used so that no fix is promised early.
- **Response caching:** Successful model responses are saved, which reduces cost on repeated runs.
- **Rate limiting:** Requests are paced to stay within free-tier limits, with retries for temporary errors when run locally.

### Faculty Review Console

- Report queue grouped by question and ordered by priority (P1, P2, P3).
- Filters for pending, unchanged, completed and all reports, along with search.
- Proper display of mathematical expressions using native MathML.
- Before, after, side-by-side and highlighted views of proposed changes.
- AI evidence, confidence score and results of the independent solutions.
- Approve, edit, reject and undo actions.
- A second confirmation for answer-key changes and other higher-risk edits.
- Bulk approval for low-risk text fixes only; answer-key changes are excluded.
- Preview of the reply sent to the student.
- Audit log with JSON export.
- A separate view for issues found by the audit.
- "Try a new report" option, which runs live triage without applying any change.
- Keyboard shortcuts:

| Key | Action |
|---|---|
| `J` / `K` | Next / previous report |
| `A` | Approve |
| `R` | Reject |
| `E` | Edit |
| `U` | Undo |

## Designed for a Faculty Member at 10 PM

The console is designed around one user: a faculty member checking around 60 reports late at night. The aim is to reduce reading, clicking and the chance of mistakes.

| Need | How the console addresses it |
|---|---|
| Know where to start | Questions are ordered by priority, so serious problems such as wrong answer keys appear near the top. |
| Avoid reading the same question repeatedly | Reports are grouped by question, and all student comments on it are shown together. |
| Understand a case quickly | The verdict, route, confidence, evidence and blind solutions appear on one screen. |
| See exactly what will change | Changes are highlighted, with before, after and side-by-side views. Answer-key changes show the old and new key. |
| Work with less effort | Keyboard shortcuts are provided, and the next report opens after a decision. |
| Prevent mistakes when tired | Answer-key and higher-risk changes need a second confirmation within six seconds. Saving a manually edited proposal approves it directly. |
| Recover from a wrong click | The last decision can be undone. |
| Clear simple fixes together | Low-risk text fixes can be approved in bulk after a confirmation. Answer-key changes are excluded. |
| Track progress | A progress bar and counts show pending and completed reports. |
| Resume later | Decisions and the audit log remain saved in the same browser. |

## Tech Stack

| Layer | Technology |
|---|---|
| Triage engine | Python |
| HTML parsing | BeautifulSoup |
| Language model | Groq API, default `openai/gpt-oss-20b` |
| Alternative provider | Google Gemini API |
| Frontend | HTML, CSS, JavaScript (no framework) |
| Mathematics display | MathML |
| Backend for live triage | Python serverless function on Vercel |
| Data storage | JSON files; browser `localStorage` for decisions and audit log |

## Methodology

```
Student report + Question
          |
          v
Convert HTML and MathML to plain text
          |
          v
Two blind solutions  +  Rule-based audit
          |
          v
Model gives verdict, repair, edit and reply
          |
          v
Safety guards written in code
          |
          v
auto_apply / faculty_review / no_change
          |
          v
Faculty console (human decision)
```

1. **Preprocessing:** Question HTML and MathML are converted into readable text, preserving fractions, roots, powers and subscripts.
2. **Blind solving:** Two differently worded prompts ask the model to solve the question. One also asks it to verify the answer. The solutions are stored and reused for reports on the same question.
3. **Audit:** Rule-based checks identify structural problems without using the model.
4. **Verdict:** The model receives the question, stored key, solution, error history, blind solutions, audit results and student comment.
5. **Structured output:** Prompts include worked examples and request JSON. With `gpt-oss` models on Groq, a strict JSON schema is enforced. Temperature is set to zero.
6. **Validation:** Code checks the verdict, repair type, edit and confidence.
7. **Routing:**
   - `no_change`: the verdict is not a defect.
   - `auto_apply`: a valid edit exists, the repair type permits it, confidence is at least 0.85, and the additional guards pass.
   - `faculty_review`: all other defects, and reports where processing fails.
8. **Human review:** Faculty make the final decision in the console.

### Priority Order

Each report receives a score based on the severity of the repair type and the AI confidence. A question's score also increases when more students report it. Wrong answer keys carry the highest weight because they penalise students who answer correctly.

### Design Principle

The student's comment is treated as a lead to investigate, not as an instruction. The model proposes changes, code restricts them, and a person approves them.

## Results

The committed `results.json` covers all 44 reports.

| Verdict | Count |
|---|---|
| `defect` | 21 |
| `no_error` | 14 |
| `not_actionable` | 5 |
| `already_fixed` | 1 |
| `app_issue` | 1 |
| `language_mode` | 1 |
| `display_issue` | 1 |

| Route | Count |
|---|---|
| `auto_apply` | 12 |
| `faculty_review` | 11 |
| `no_change` | 21 |

Two reports (`R003` and `R024`) ended in a processing error and were sent to faculty review.

`unreported.json` contains 22 audit flags. These include flags on questions that already have student reports.

These figures describe the output of the system. They are not a measure of accuracy.

## Project Structure

```
acadza_assign/
├── engine.py            # Triage pipeline, prompts and guards
├── api/
│   └── triage.py        # Serverless function for live triage
├── public/
│   ├── index.html       # Faculty review console
│   └── data/            # Data loaded by the console
├── data/                # Questions, reports, taxonomy and stored solutions
├── .cache/              # Cached model responses
├── results.json         # Triage output for all reports
├── unreported.json      # Audit findings
├── PRODUCT.md           # Product decisions
├── PROMPTS.md           # Prompts used during development
├── requirements.txt
└── vercel.json
```

## Setup and Usage

### Prerequisites

- Python 3.8 or later
- A Groq API key, from [console.groq.com](https://console.groq.com)

### Installation

```bash
git clone https://github.com/aishwaryavaidya05/acadza_assign.git
cd acadza_assign
pip install -r requirements.txt
```

### Set the API Key

macOS or Linux:

```bash
export GROQ_API_KEY="your_key"
```

Windows PowerShell:

```powershell
$env:GROQ_API_KEY = "your_key"
```

The API key should never be committed to the repository.

### Run the Engine

Running the engine overwrites `results.json`, `unreported.json` and files in `public/data/`. A partial run writes only the selected reports.

```bash
python engine.py                    # process all reports
python engine.py --llm-audit        # also solve all questions to find possible wrong keys
python engine.py --limit 5          # process the first five reports
python engine.py --only R001,R002   # process selected reports
```

### Open the Console

```bash
cd public
python -m http.server 8000
```

Open `http://localhost:8000`. The console loads precomputed results. Live triage requires the deployed serverless function.

### Environment Variables

| Variable | Purpose | Default |
|---|---|---|
| `GROQ_API_KEY` | Key for Groq | Required for Groq |
| `GEMINI_API_KEY` | Key for Gemini | Required for Gemini |
| `PROVIDER` | `groq` or `gemini` | `groq` |
| `MODEL` | Model name | `openai/gpt-oss-20b` (Groq), `gemini-3.1-flash-lite` (Gemini) |
| `RPM` | Requests per minute | 20 locally, 60 on Vercel |
| `TPM` | Estimated tokens per minute | 7000 |
| `HOURLY_LIMIT` | Live requests per IP per hour | 20 |

## Deployment

1. Import the repository into Vercel and choose the "Other" framework preset.
2. Add `GROQ_API_KEY` as an environment variable.
3. Deploy the project.

If live triage is unavailable, the console displays a message and shows the precomputed result where one exists.

## Limitations

- This is a one-day prototype, so the interface is simple and has not been polished or tested extensively.
- The model can make mistakes, particularly in complex mathematical and scientific problems.
- Two solutions from the same model are not fully independent checks.
- The model receives question text and image references, but does not view the images.
- Approved changes are recorded in the browser only. They do not update a question database.
- The audit log is not shared between users or devices.
- The hourly limit on live triage applies per server instance.

## Future Scope

- **Improve the user interface.** This was a one-day prototype, so the console is kept simple. Planned improvements include a cleaner layout, better mobile support, clearer visual hierarchy in the review queue, and a more polished before/after view.
- Store decisions and audit logs in a shared database.
- Add faculty login and user roles.
- Use a second model to verify answer-key changes.
- Add image understanding for figure-based questions.
- Measure accuracy against a faculty-verified benchmark.
- Track the percentage of model responses that follow the required schema.