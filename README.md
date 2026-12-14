# Back-End Development Capstone

Django web application integrating catalog models (`Picture`, `Song`), admin management, and views for songs, pictures, and concerts.

## Setup & Migrations
```bash
python -m venv .venv
.venv\Scripts\activate
pip install django requests
python manage.py makemigrations
python manage.py migrate
