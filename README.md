Sure — here is the **entire `README.md` in one single block** so you can **copy once and paste once** into VS Code.

````md
# Hands-On L3 – Docker, PostgreSQL, Flask & Redis (Docker Compose)

**Name:** Vamsi Aakash Samudrala  
**Course:** Cloud Computing  
**Assignment:** Hands-On L3  
**GitHub Repo Link:** (paste your repo link here)

---

## Objective
This hands-on demonstrates:
- Running PostgreSQL using Docker
- Running a Flask application
- Connecting Flask with Redis using Docker Compose
- Verifying execution using Docker Desktop and browser output
- Logging errors faced using GitHub Issues

---

## Prerequisites
Docker Desktop must be installed and running.

Verify:
```bash
docker -v
docker compose version
docker info
````

---

## Part A: PostgreSQL Using Docker

### Step 1: Pull PostgreSQL Image

```bash
docker pull postgres
```

### Step 2: Run PostgreSQL Container

```bash
docker run -d -p 5432:5432 --name postgres1 -e POSTGRES_PASSWORD=pass12345 postgres
```

### Step 3: Access PostgreSQL Inside Container

```bash
docker exec -it postgres1 bash
psql -d postgres -U postgres
```

Verify connection (inside psql):

```sql
\l
```

Exit psql:

```sql
\q
```

Exit container:

```bash
exit
```

---

## Part B: Flask + Redis Using Docker Compose

### Create Project Folder (Host Machine)

```bash
mkdir -p hands-on-l3
cd hands-on-l3
```

---

## Project Files (All Code)

### requirements.txt

```txt
flask
redis
```

### app.py

```python
import time
import redis
from flask import Flask

app = Flask(__name__)
cache = redis.Redis(host="redis", port=6379)

def get_hit_count():
    retries = 5
    while True:
        try:
            return cache.incr("hits")
        except redis.exceptions.ConnectionError as exc:
            if retries == 0:
                raise exc
            retries -= 1
            time.sleep(0.5)

@app.route("/")
def hello():
    count = get_hit_count()
    return f"Hello World! I have been seen {count} times.\n"
```

### Dockerfile

```dockerfile
FROM python:3.7-alpine
WORKDIR /code
ENV FLASK_APP=app.py
ENV FLASK_RUN_HOST=0.0.0.0
RUN apk add --no-cache gcc musl-dev linux-headers
COPY requirements.txt requirements.txt
RUN pip install -r requirements.txt
EXPOSE 5000
COPY . .
CMD ["flask", "run"]
```

### compose.yaml

```yaml
version: "3.9"
services:
  web:
    build: .
    ports:
      - "8000:5000"
    depends_on:
      - redis

  redis:
    image: "redis:alpine"
```

---

## Running the Application

### Step 1: Build and Start Containers

```bash
docker compose up --build
```

### Step 2: Open in Browser

```text
http://localhost:8000
```

Refresh the page a few times to confirm the counter increases:

```text
Hello World! I have been seen X times.
```

### Step 3: Stop Containers

Press:

```text
Ctrl + C
```

Then run:

```bash
docker compose down
```

(Optional) Stop PostgreSQL:

```bash
docker stop postgres1
```

---

## Screenshots (Proof of Execution)

Screenshots are stored in the `screenshots/` folder.

### 1) PostgreSQL Container Running (Docker Desktop)

This confirms `postgres1` is running and port `5432:5432` is mapped to the host.
![PostgreSQL running](screenshots/01_postgres_running_docker_desktop.png)

### 2) PostgreSQL Verification in Terminal (`psql` + `\l`)

This shows successful PostgreSQL access and lists databases using `\l`.
![psql list databases](screenshots/02_psql_database_list.png)

### 3) Docker Compose Containers Running (`web` + `redis`)

This verifies both Flask and Redis services are running together via Docker Compose.
![compose containers running](screenshots/03_compose_containers_running_docker_desktop.png)

### 4) Browser Output – Hit Counter

This confirms the Flask app is connected to Redis and increments the counter on refresh.
![browser output](screenshots/04_browser_output_hit_counter.png

## Errors Faced (Logged in GitHub Issues)
1. **Docker daemon not running**

   * Error: Cannot connect to Docker daemon (`docker.sock`)
   * Fix: Started Docker Desktop and verified using `docker info`
2. **Created project folder inside PostgreSQL container**

   * Identified by `root@container` prompt
   * Fix: Exited container and created project directory on host machine

3. **Docker Compose warning**

   * Warning: `version` attribute is obsolete
   * Impact: No impact on execution

---

 and I’ll edit the 4 image lines for your exact names.
```
