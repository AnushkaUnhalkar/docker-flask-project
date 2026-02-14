# Dockerized Flask Web Application with MySQL

## Run the Project

Make sure Docker and Docker Compose are installed.

### Step 1: Build and Start Containers
docker compose up --build

### Step 2: Open Browser
http://localhost:5000

### Step 3: Stop Containers
docker compose down



🚀 HOW IT WORKS
Flask runs inside one container
MySQL runs inside another container
Docker Compose connects them using service name db
Data is stored in a Docker volume (mysql_data)
Environment variables are loaded from .env
Everything starts using a single command


✅ FINAL COMMANDS TO RUN PROJECT

Open terminal inside docker-flask-project folder:
docker compose up --build

To stop:
docker compose down

To remove volumes (optional reset):
docker compose down -v
