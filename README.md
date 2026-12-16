# Personal Portfolio — Django

A responsive, admin-managed personal portfolio built with Django, SQLite, HTML, CSS and Bootstrap 5. All portfolio content is managed in Django Admin; the public pages are read-only.

## Features
- Home, About, Projects, Skills, Education, Achievements, Certifications and Contact sections
- Profile picture and project/achievement images uploaded through Django Admin
- SQLite database (default; no external database required)
- Bootstrap responsive layout
- Admin-managed navigation, hero text, social links, skills and portfolio entries
- WhiteNoise static-file serving for simple deployments

## 1. Run locally (Windows PowerShell)
```powershell
py -3.11 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser
python manage.py runserver
```
Open http://127.0.0.1:8000/ and admin at http://127.0.0.1:8000/admin/.

If PowerShell blocks activation, run:
```powershell
Set-ExecutionPolicy -Scope Process -ExecutionPolicy Bypass
.venv\Scripts\Activate.ps1
```

## 2. Add your content
Log in to `/admin/`. Create a **Site profile** first. Then add skills, projects, education, achievements, certifications and social links. Upload your profile photo and project images there. The home page displays featured projects and the latest content.

A starter Site profile is not automatically created; this avoids publishing invented personal details. Use your real email, links and biography.

## 3. Before deployment
- Set a long, unique `DJANGO_SECRET_KEY` environment variable.
- Set `DJANGO_DEBUG=False`.
- Set `DJANGO_ALLOWED_HOSTS` to your deployment hostname (comma-separated).
- Set `CSRF_TRUSTED_ORIGINS` to full HTTPS origins (comma-separated), if required by your host.
- Run `python manage.py migrate` and `python manage.py collectstatic`.
- Keep a backup of `db.sqlite3` and `media/`. SQLite and uploaded media are stored on the server filesystem; a free host with an ephemeral filesystem can erase them on redeploy/restart.

## 4. Free hosting — practical option
You can deploy this Django app on a free-tier Python web host such as PythonAnywhere, subject to its current free-account limits and availability:
1. Create an account and a new **Manual configuration / Django** web app (choose a supported Python version).
2. Upload this project or clone your Git repository into your home directory.
3. Create a virtual environment and install `requirements.txt`.
4. Open the web app's WSGI configuration file and replace its contents with the following (change the username and project folder if needed):

```python
import os, sys
project_home = '/home/yourusername/django_personal_portfolio'
if project_home not in sys.path:
    sys.path.insert(0, project_home)
os.environ['DJANGO_SETTINGS_MODULE'] = 'portfolio_site.settings'
os.environ['DJANGO_SECRET_KEY'] = 'paste-a-long-random-secret-here'
os.environ['DJANGO_DEBUG'] = 'False'
os.environ['DJANGO_ALLOWED_HOSTS'] = 'yourusername.pythonanywhere.com'
from django.core.wsgi import get_wsgi_application
application = get_wsgi_application()
```
5. In the web-app settings, set the virtualenv path to the virtual environment you created (for example `/home/yourusername/.virtualenvs/portfolio-env`).
6. In a Bash console, activate that environment and install packages:

```bash
source ~/.virtualenvs/portfolio-env/bin/activate
cd ~/django_personal_portfolio
pip install -r requirements.txt
python manage.py migrate
python manage.py collectstatic --noinput
python manage.py createsuperuser
```

If you already created a superuser locally, create a new one on the hosted database; local SQLite files are not automatically uploaded by this process.
7. In the web-app settings, set the static files mapping URL `/static/` to the `staticfiles` directory inside the project. For uploaded images, map `/media/` to the project's `media` directory if your plan supports media mappings; otherwise use the Django app's media handling only for a temporary demo and understand that it is not an ideal production setup.
8. Reload the web app and visit its HTTPS URL.
9. Open `/admin/`, create your Site profile, then upload your profile/project images.

Important: PythonAnywhere's current free-account documentation lists 512 MiB disk, 100 CPU seconds, one web app, two consoles and a one-month expiry. SQLite is available, but PythonAnywhere notes that filesystem-based SQLite is slower in the cloud and is not recommended by them as a production database. Confirm current limits before deployment. Back up `db.sqlite3` and `media/` regularly; do not assume free hosting is permanent or suitable for sensitive data.

## 5. Other deployment choices
Render and similar platforms may offer free trials/limited free services, but free web services can sleep and local disk may be ephemeral. For this SQLite-only project, use a host that explicitly provides persistent storage for the database and uploaded media, or accept that data may be lost and maintain backups. This app intentionally does not configure PostgreSQL.

## 6. Security checklist
- Never commit `db.sqlite3`, uploaded `media/`, `.env`, or your secret key.
- Use HTTPS.
- Use a strong admin password and enable MFA on the hosting account.
- Keep Django and dependencies updated.
- Do not leave `DEBUG=True` in production.
- Back up SQLite and media regularly.
