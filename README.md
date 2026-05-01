# Django Gift Platform

A Django web application for managing and browsing gift items, exploring Django ORM, admin, and templates.

## Tech Stack
- Python 3.10+, Django 5.0, Pillow, python-decouple, SQLite

## Setup
```bash
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cp .env.example .env
python manage.py migrate && python manage.py runserver
```

## License
MIT
