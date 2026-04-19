# research-codes

Research workspace with a reproducible Python environment using Docker and JupyterLab.

## Project contents

- `docker-compose.yml` — starts the research environment and JupyterLab on port `8888`
- `Dockerfile` — Python 3.11 slim image with project dependencies
- `requirements.txt` — Python dependencies
- `genalgo.ipynb` — starter notebook
- `geneticAlg.py` — placeholder Python script (currently empty)
- `TEAM_DOCKER_GUIDE.md` — team-focused Docker workflow guide

## Requirements

- Docker Desktop (or Docker Engine + Docker Compose)

## Quick start (recommended)

From the repository root:

```bash
docker compose up --build
```

Then open:

- http://localhost:8888

Use the token defined in `docker-compose.yml` (`JUPYTER_TOKEN`).

## Run a Python script inside the container

```bash
docker compose run --rm research-env python geneticAlg.py
```

## Stop the environment

```bash
docker compose down
```

## Optional: local (non-Docker) setup

```bash
python -m venv .venv
source .venv/bin/activate  # Windows: .venv\\Scripts\\activate
pip install --upgrade pip
pip install -r requirements.txt
```

## Notes

- The default Jupyter token in `docker-compose.yml` is `change-this-token`; update it before sharing publicly.
- For detailed team workflow, see `TEAM_DOCKER_GUIDE.md`.
