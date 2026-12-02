# Formly

**Fill once. Apply anywhere.**

An AI assistant that helps fill in long online forms. It reads each form, matches its fields to details you have already provided, and prepares the entries for you to review before anything is submitted.

## How It Works

1. **Build your profile once** - Upload your CV (PDF) or enter details manually. Formly parses it with LLM extraction and stores everything in a persistent SQLite database.

2. **Paste any form URL** - Formly opens it with Playwright, reads every field (label, type, options, character limits), and understands what the form is asking for.

3. **Field matching** - An LLM matches form fields to your profile data by meaning rather than by exact label, so "Academic Background" reaches education and "Previous Employment" reaches work history.

4. **Conversational gap filling** - When information is missing, Formly asks naturally:
   > "This form asks for your phone number - I don't have that yet. What is it?"

   Every answer is saved permanently. The same question is never asked twice.

5. **Draft answers** - For open-ended questions, Formly can suggest a draft from the details already in your profile. Drafts are a starting point for the user to rewrite in their own words, not a finished answer.

6. **Human review gate** - Full preview of every filled field before anything is submitted. Edit any answer. You explicitly approve.

7. **Submission** - Playwright fills and submits the form. CAPTCHAs are detected and the user is asked to solve them manually.

## Architecture

```
formly/
    formly/
        api.py             # FastAPI app the dashboard talks to
        agent.py           # Orchestrates a fill: read, match, ask, write
        config.py          # Paths, env, constants
        db.py              # Profile store, grows with every form
        groq_client.py     # LLM REST wrapper
        cv_parser.py       # PDF CV to structured profile via LLM
        form_reader.py     # Playwright form field extraction
        vision_agent.py    # Screenshot fallback when the DOM is unreadable
        matcher.py         # LLM semantic field matching
        gap_filler.py      # Conversational Q&A for missing data
        essay_writer.py    # Draft suggestions for open-ended questions
        form_filler.py     # Playwright form filling and submission
    dashboard/             # Next.js UI
        app/profile/       # Profile management
        app/fill/          # The form-filling flow
        app/history/       # Application log
    Dockerfile             # Deploys to Render
```

### Why Conversational Gap Filling?

A form will always contain something the profile has never seen. The options are to skip the field, to fail, or to ask. Formly asks, one question at a time, at the point the field comes up:

- **One question at a time**, rather than a list of thirty at the start
- **The question names the form**, so it is clear what the answer is for
- **Answers are written back to the profile**, so the same field is only ever asked once
- **The profile grows with use**, so later forms need fewer questions

### Database Design

The profile DB uses a hybrid approach:
- **Key-value `profile` table** - Absorbs any field type without schema changes. When a new form asks for "emergency contact phone", it gets stored as a new key.
- **Structured tables** for work, education, skills - These are naturally one-to-many and benefit from their own schema.
- **Draft archive** - Suggested drafts are saved for reference.
- **Application log** - Full submission history with field snapshots.

## Quick Start

```bash
# Clone and install
git clone https://github.com/Balisa50/formly.git
cd formly
python -m venv .venv
source .venv/bin/activate    # Windows: .venv\Scripts\activate
pip install -r requirements.txt
playwright install chromium

# Configure
cp .env.example .env
# Add your GROQ_API_KEY to .env

# Run
streamlit run app.py
```

## Demo Walkthrough

### Filling a job application

1. **Upload a CV** on the Profile page. Formly extracts work history, education and skills.
2. **Paste the application URL** on Fill Form. Formly scans the page and lists its fields.
3. **Matching**: name, email, phone, education and similar fields are filled from the profile.
4. **Gap filling**: for anything missing, Formly asks one question at a time and saves the answer to the profile.
5. **Review**: every filled field is shown with a confidence indicator. The user edits anything that is wrong and approves.
6. **Submit**: only after approval does Playwright fill and submit the form. The application is logged in History.

## Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `GROQ_API_KEY` | Yes | Groq API key for LLaMA 3 access |

## Stack

- **Streamlit** - Chat UI and dashboard
- **Playwright** - Browser automation for form reading and submission
- **Groq LLaMA 3.3 70B** - CV parsing, semantic matching, draft suggestions
- **PyPDF2** - PDF text extraction
- **SQLite** - Persistent profile database

## License

MIT
