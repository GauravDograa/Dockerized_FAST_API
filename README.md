# FastAPI Learning Project

This project is a small FastAPI application created to learn how to build, validate, run, and containerize an API service. The domain-specific model is only used as sample backend logic; the main learning focus is FastAPI and Docker.

## What I Learned About FastAPI

### 1. Creating an API App

FastAPI applications start by creating an app object:

```python
from fastapi import FastAPI

app = FastAPI()
```

Routes are then added with decorators like `@app.get()` and `@app.post()`.

### 2. Building API Endpoints

The backend has:

- `GET /` for a basic health message
- `POST /predict` for accepting JSON input and returning a prediction response
- `/docs` for automatic Swagger UI documentation
- `/redoc` for alternative API documentation

FastAPI automatically creates interactive API docs from the route definitions and request models.

### 3. Request Validation With Pydantic

The request body is validated using a Pydantic model:

```python
class UserInput(BaseModel):
    age: Annotated[int, Field(..., gt=0, lt=120)]
```

This means FastAPI checks incoming JSON before the route logic runs. If invalid data is sent, FastAPI returns a validation error automatically.

### 4. Type Hints Matter

FastAPI uses Python type hints to understand request and response shapes. Types like `int`, `float`, `bool`, `str`, and `Literal[...]` help FastAPI validate data and generate clear API documentation.

### 5. Computed Fields

The project uses computed fields to derive values from incoming data before passing it to the backend logic. This keeps request handling clean and makes derived values reusable.

### 6. Running FastAPI With Uvicorn

FastAPI needs an ASGI server to run. This project uses Uvicorn:

```powershell
uvicorn app:app --host 0.0.0.0 --port 8000
```

Here:

- `app` before the colon means `app.py`
- `app` after the colon means the FastAPI object
- `0.0.0.0` allows Docker to expose the service outside the container

## Dockerization Learning

Docker was added so the app can run the same way on any machine.

### Backend Container

The backend uses [Dockerfile](./Dockerfile):

```dockerfile
FROM python:3.11-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY app.py model.pkl ./

EXPOSE 8000

CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```

Important Docker lessons:

- Use `python:3.11-slim` instead of copying a local virtual environment.
- Copy `requirements.txt` first so Docker can cache dependency installation.
- Use `--host 0.0.0.0` so the API is reachable from outside the container.
- Pin dependency versions when loading serialized ML models.

### Frontend Container

The Streamlit frontend has a separate [Dockerfile.frontend](./Dockerfile.frontend). It runs on port `8501`.

The frontend reads the backend URL from an environment variable:

```python
API_URL = os.getenv("API_URL", "http://localhost:8000/predict")
```

This matters because inside Docker Compose, one container should call another container by service name, not by `localhost`.

### Docker Compose

[compose.yaml](./compose.yaml) runs both services:

- FastAPI backend on `http://localhost:8000`
- Streamlit frontend on `http://localhost:8501`

Run both:

```powershell
docker compose up -d
```

Stop both:

```powershell
docker compose down
```

## Run Locally Without Docker

Install backend dependencies:

```powershell
pip install -r requirements.txt
```

Run FastAPI:

```powershell
uvicorn app:app --reload
```

Install frontend dependencies:

```powershell
pip install -r requirements-frontend.txt
```

Run Streamlit:

```powershell
streamlit run frontend.py
```

## Run With Docker

Build and start:

```powershell
docker compose up -d --build
```

Open:

- FastAPI docs: `http://localhost:8000/docs`
- Streamlit app: `http://localhost:8501`

## Project Structure

```text
.
├── app.py
├── frontend.py
├── model.pkl
├── requirements.txt
├── requirements-frontend.txt
├── Dockerfile
├── Dockerfile.frontend
├── compose.yaml
├── .dockerignore
├── .gitignore
└── README.md
```

