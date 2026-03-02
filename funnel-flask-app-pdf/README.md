# Funnel Flask App (CSV + PDF)

## Local
```bash
python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python app.py
```
http://localhost:5000

## Render
Build: `pip install -r requirements.txt`
Start: `gunicorn wsgi:app`
