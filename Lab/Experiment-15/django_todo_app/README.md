# Dockerized Django Todo Application

**Experiment 15 — Backend Development | Final Examination Task**

A Django-based Todo application packaged with Docker. It supports creating, viewing, editing, completing/reopening, and deleting tasks. SQLite is stored in a host-mounted directory so records survive container removal and recreation.

## Technologies

- Python 3.12
- Django 5.2
- SQLite
- HTML, CSS and Django Template Language
- Docker

## Project structure

```text
django_todo_app/
├── todo/
│   ├── migrations/
│   ├── static/todo/style.css
│   ├── templates/todo/
│   ├── models.py
│   ├── urls.py
│   └── views.py
├── todo_project/
│   ├── settings.py
│   └── urls.py
├── docker-data/          # Host-mounted persistent database directory
├── manage.py
├── requirements.txt
├── Dockerfile
├── .dockerignore
└── README.md
```

## Run locally on Windows

Open PowerShell in this directory:

```powershell
py -3.12 -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
$env:DB_PATH = "$PWD\docker-data\db.sqlite3"
python manage.py migrate
python manage.py runserver
```

Open http://127.0.0.1:8000.

## Build the Docker image

Make sure Docker Desktop is running, then execute:

```powershell
docker build -t django-todo:v1 .
docker images
```

## Run with persistent storage

Run from the project directory in Windows PowerShell:

```powershell
docker run -d --name django-todo -p 8080:8000 -v "${PWD}/docker-data:/app/data" django-todo:v1
```

Open **http://localhost:8080**.

The host folder `docker-data` is mounted at `/app/data` inside the container. Django uses `DB_PATH=/app/data/db.sqlite3`, so SQLite writes directly to the mounted host directory rather than the container's writable layer.

## Verify the container

```powershell
docker ps
docker logs django-todo
docker exec django-todo python manage.py check
docker exec django-todo ls -l /app/data
```

## Persistence test (required)

1. Open the application and create a task with a recognizable title, for example `Docker persistence check`.
2. Confirm the task appears in the list.
3. Stop and remove the container:

```powershell
docker stop django-todo
docker rm django-todo
```

4. Confirm `docker-data\db.sqlite3` still exists on the Windows host.
5. Recreate the container with the **same** bind mount:

```powershell
docker run -d --name django-todo -p 8080:8000 -v "${PWD}/docker-data:/app/data" django-todo:v1
```

6. Refresh http://localhost:8080. The previously created task must still be present.

## Useful Docker commands

| Purpose | Command |
|---|---|
| Build image | `docker build -t django-todo:v1 .` |
| List images | `docker images` |
| Start container | `docker run -d --name django-todo -p 8080:8000 -v "${PWD}/docker-data:/app/data" django-todo:v1` |
| List running containers | `docker ps` |
| View logs | `docker logs django-todo` |
| Execute a command inside | `docker exec django-todo python manage.py check` |
| Stop container | `docker stop django-todo` |
| Remove container | `docker rm django-todo` |

## Notes

- The image contains application code and dependencies; the SQLite database is kept outside the image in the mounted host directory.
- Do not delete or replace `docker-data\db.sqlite3` if you need to preserve records.
- This configuration is intended for a local academic Docker demonstration. Before public production deployment, configure a strong secret key, restricted allowed hosts, HTTPS, secure cookies, and a production database.
- GitHub Pages hosts the experiment documentation only. It does not execute the Django backend or Docker container.
