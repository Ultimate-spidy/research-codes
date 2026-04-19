# Team Docker Guide (codes)

This project uses Docker so everyone runs the same Python environment.

## 1) One-time setup (each teammate)

1. Install Docker Desktop.
2. Clone the repository.
3. Go to the folder:

```powershell
cd codes
```

## 2) Start the environment (Jupyter)

```powershell
docker compose up --build
```

Open: http://localhost:8888

Use token from `docker-compose.yml` (`JUPYTER_TOKEN`).

## 3) Run your Python file in the same environment

```powershell
docker compose run --rm research-env python geneticAlg.py
```

## 4) Install a new package in Docker env only

Install inside running container:

```powershell
docker compose exec research-env pip install seaborn
```

Then save dependency so teammates get it too:

```powershell
docker compose exec research-env pip freeze > requirements.txt
```

Rebuild after changing `requirements.txt`:

```powershell
docker compose up --build
```

## 5) Share with teammates

Share through Git:
- `codes/Dockerfile`
- `codes/docker-compose.yml`
- `codes/requirements.txt`
- your code/notebooks

Teammates only need:

```powershell
cd codes
docker compose up --build
```

## 6) Git setup for this project (first time)

Run from project root:

```powershell
cd ..
git init
git add .
git commit -m "Initial Dockerized research environment"
```

Create a remote repo (GitHub), then:

```powershell
git remote add origin <your-repo-url>
git branch -M main
git push -u origin main
```

## 7) Daily team workflow

1. Pull latest code:

```powershell
git pull
```

2. If dependencies changed, rebuild:

```powershell
cd codes
docker compose up --build
```

3. If no dependency changes, normal start:

```powershell
cd codes
docker compose up
```

## 8) Useful commands

Stop containers:

```powershell
docker compose down
```

See running containers:

```powershell
docker ps
```

Open shell in container:

```powershell
docker compose exec research-env sh
```
