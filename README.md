# AI CV & Resume Builder

A complete, responsive Flask application for creating role-focused CVs. It includes secure authentication, resume editing, live previews, AI-assisted suggestions, PDF/DOCX export, synthetic dataset processing, and automated tests.

## Problem and objectives

Students often struggle to present skills, projects, and experience clearly. This application provides a structured editor and honest improvement tools while preserving control of every user-entered fact.

## Features

- Signup, login, logout, password hashing, CSRF protection, and route ownership checks
- Dashboard with CV completion, duplicate, edit, delete, and export actions
- Repeatable education, skill, project, experience, certification, and achievement sections
- Modern and elegant live-preview templates
- Rule-based fallback AI plus optional OpenAI-compatible LLM API
- Role recommendations with manual skill confirmation
- PDF and DOCX export
- Synthetic 20-profile dataset and preprocessing script
- Pytest Flask test client coverage

## Technology stack

- Flask: web server and routing
- Jinja2: server-side templates
- Bootstrap 5: responsive UI
- Flask-SQLAlchemy/SQLite: database and ORM
- Flask-Login: authenticated sessions
- Flask-WTF/WTForms: forms and CSRF
- Werkzeug: secure password hashing
- Pandas: dataset processing
- ReportLab: PDF export
- python-docx: DOCX export
- Pytest: automated testing

## Architecture

```text
app/
  auth/ dashboard/ profile/ resume/ ai/ export/
  templates/
  static/css/ static/js/
dataset/
docs/
tests/
generated_cvs/
config.py
run.py
```

## Setup on Windows in VS Code

```powershell
python -m venv venv
venv\Scripts\activate
pip install -r requirements.txt
copy .env.example .env
python -c "from app import create_app; app=create_app(); print('Database initialized')"
python run.py
```

Open http://127.0.0.1:5000.

## Environment variables

Copy `.env.example` to `.env`. `SECRET_KEY` must be replaced in production. Set `LLM_API_URL` and `LLM_API_KEY` only if an OpenAI-compatible endpoint is available. Leave them empty to use the visible rule-based fallback. Set `SESSION_COOKIE_SECURE=true` only when running HTTPS.

## Dataset

The included JSON and CSV profiles are synthetic. The `uhfew/resumes` Hugging Face source is referenced for project requirements, but its license and record status must be checked on https://huggingface.co/datasets/uhfew/resumes before external use.

```powershell
python dataset\process_dataset.py
```

The script prints shape, columns, data types, missing values, and sample records. It writes `dataset/sample_profiles.json` and `dataset/processed_profiles.csv`.

## Testing

```powershell
pytest -v
```

Tests cover signup/password storage, resume ownership, save/PDF behavior, fallback AI labeling, and cross-user denial.

## Git commands

```powershell
git init
git add .
git commit -m "Initial project setup"
git commit -m "Implement user authentication"
git commit -m "Add profile editor and CV generation"
git commit -m "Implement AI CV assistance"
git commit -m "Add templates and PDF export"
git commit -m "Add testing and documentation"
git branch -M main
git remote add origin <GitHub repository URL>
git push -u origin main
```

## GitHub collaborator

Open repository **Settings > Collaborators and teams > Add people**, enter `malaikarajpoot523@gmail.com`, and select the invitation role. This README cannot claim that an invitation was sent; complete it through GitHub and save a screenshot if required.

## Assignment placeholders

- GitHub repository URL: `<ADD AFTER PUBLISHING>`
- Collaborator invitation screenshot: `<ADD SCREENSHOT>`
- Git commit history screenshot: `<ADD SCREENSHOT>`
- Application screenshots: `<ADD SCREENSHOT>`
