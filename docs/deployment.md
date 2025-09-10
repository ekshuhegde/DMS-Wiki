# Deployment Guide

## Local Development Setup

### Requirements
- Python 3.10+
- pip
- PostgreSQL / MySQL
- Redis (optional, for caching)

### Install Dependencies
python -m venv venv
source venv/bin/activate   # For Windows: venv\Scripts\activate
pip install -r requirements.txt

### Apply Migrations
python manage.py migrate

### Run Development Server
python manage.py runserver

Access the app at: http://127.0.0.1:8000


## Environment Variables (.env)

DJANGO_SECRET_KEY=your-secret-key
DATABASE_URL=postgres://user:password@localhost:5432/dbname
EMAIL_HOST=smtp.example.com
EMAIL_USER=user@example.com
EMAIL_PASSWORD=your-email-password


## Production Deployment (Gunicorn + Nginx)

### Steps:
1. Collect static files:
python manage.py collectstatic

2. Run Gunicorn:
gunicorn core.wsgi:application --bind 0.0.0.0:8000 --workers 4

3. Example Nginx Configuration:
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://127.0.0.1:8000;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
    }
}


## Security Checklist for Production
- DEBUG = False
- Secure SECRET_KEY
- ALLOWED_HOSTS configured properly
- HTTPS with SSL certificate
- Correct database user permissions
- Run app under isolated user (never root)
