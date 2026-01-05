# FastAPI Project

A Python web application built with FastAPI, managed with Poetry.

## Prerequisites

Install Poetry if you haven't already:
```bash
curl -sSL https://install.python-poetry.org | python3 -
```

Or using pip:
```bash
pip install poetry
```

## Setup

1. Install dependencies using Poetry:
```bash
poetry install
```

This will create a virtual environment and install all dependencies.

2. Activate the Poetry shell (optional):
```bash
poetry shell
```

Alternatively, you can run commands using `poetry run`:
```bash
poetry run uvicorn main:app --reload
```

## Running the Application

Start the development server:
```bash
poetry run uvicorn main:app --reload
```

Or if you're in the Poetry shell:
```bash
uvicorn main:app --reload
```

The API will be available at:
- API: http://localhost:8000
- Interactive API docs (Swagger UI): http://localhost:8000/docs
- Alternative API docs (ReDoc): http://localhost:8000/redoc

## Endpoints

- `GET /` - Root endpoint
- `GET /health` - Health check endpoint

## Adding Dependencies

To add a new dependency:
```bash
poetry add <package-name>
```

To add a development dependency:
```bash
poetry add --group dev <package-name>
```

## Project Structure

```
.
├── main.py              # FastAPI application
├── pyproject.toml       # Poetry configuration and dependencies
├── README.md           # This file
└── .gitignore          # Git ignore file
```
