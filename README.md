# 🎬 Movie Rating System (Backend)

A robust movie management and rating system built with **FastAPI** and **PostgreSQL**. This project demonstrates a clean, production-ready backend architecture following industry best practices and strict Python conventions.

---

## 🏗️ Architectural Overview (Layered Design)

To ensure Separation of Concerns, the project is organized into three distinct layers:

- **Controller (API Layer):** Handles HTTP endpoints using FastAPI (`/api/v1/movies`), validates inputs, and returns standardized JSON responses.
- **Service (Business Logic Layer):** Implements core business logic (e.g., managing movies and ratings) and orchestrates data between layers.
- **Repository (Data Access Layer):** Manages direct database interactions via SQLAlchemy and handles CRUD operations.

---

## 🛠️ Tech Stack

- **Language:** Python 3.12+
- **Framework:** FastAPI
- **ORM & Migrations:** SQLAlchemy, Alembic (PostgreSQL)
- **Dependency Management:** Poetry
- **Containerization:** Docker & Docker Compose
- **Logging:** Standard Python `logging` module

---

## 📋 Key Features & Design Patterns

- **Dependency Injection:** Utilizes Constructor Injection to manage dependencies between layers, ensuring the code is loosely coupled and highly testable.
- **Structured Logging:** Advanced logging system (`Timestamp - Name - Level - Message`) covering info, warning, and error scenarios.
- **Global Exception Handling:** A centralized handler that catches system-wide exceptions and converts them into consistent API error responses.
- **Code Style & Conventions:** Adheres to PEP8 standards, including Type Hinting and Docstrings across modules.

---

## 🚀 Getting Started

To run the entire stack using Docker:

```bash
docker compose up --build
```

Once running, access the interactive API documentation (Swagger UI) at:
`http://localhost:8000/docs`

---

## 📊 Logging Examples

The system tracks activity with specific log levels to aid monitoring:

- **Valid Rating:** `INFO - Rating movie (movie_id=42, rating=8, route=...)` followed by `INFO - Rating saved successfully.`
- **Invalid Input:** `WARNING - Invalid rating value (movie_id=42, rating=12, route=...).`
- **System Failure:** `ERROR - Failed to save rating (movie_id=42, rating=8).`
