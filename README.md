# beachapp

A Django web app with a log-in page, a sign-up page and a small post model managed from the Django admin. A learning project.

## Tech stack

- Python
- Django 3.2
- SQLite

## What it does

- Log-in and sign-up pages (templates with client-side checks)
- `Post` model with title, text, author and publication date
- Django admin to manage posts

## Getting started

```bash
cd beachapp
python -m venv venv
venv\Scripts\activate   # Linux/macOS: source venv/bin/activate
pip install -r requirements.txt
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```

## Notes

- The forms are front-end pages only: the views do not authenticate users yet.
- For development only (`DEBUG = True`).
