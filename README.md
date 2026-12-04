# Q&A Platform — TP2 Integrador

A university project developed as the final integrative assignment for the Software Engineering course at the **National University of Río Cuarto (UNRC)**.

The application explores a question-and-answer platform where students can publish questions, organize them by categories and tags, and receive answers from other users or an AI assistant.

> **Project status:** The academic assignment has been completed and approved. Development is currently paused. The repository is preserved as a record of the project and the concepts explored during its development; it is not presented as a production-ready application.

## Main Features

The project includes the following implemented areas:

- User registration and user-related views.
- Question creation and browsing.
- Categorization and tagging of questions.
- Answers associated with questions, including accepted-answer handling.
- AI-generated answers through configurable language-model providers.
- An extensible provider integration based on the Strategy pattern.

## Technical Overview

| Technology | Purpose |
|---|---|
| Python 3.13+ | Main programming language |
| Flask | Web application framework |
| SQLAlchemy / Flask-SQLAlchemy | ORM and database integration |
| SQLite | Development database |
| Alembic | Database migration tooling included as a dependency |
| pytest | Testing |
| Ruff | Linting and code quality |

## Design & Architecture

The codebase is organized into separate packages for models, routes, services, templates, and static assets.

Some of the design concepts explored in the project include:

- **Application factory:** the Flask application is created through a `create_app` function.
- **Polymorphic authorship:** a shared `Author` model represents both registered users and AI agents, allowing answers to reference a common author abstraction.
- **Strategy pattern:** AI response generation is delegated to a provider strategy, with implementations for OpenAI and Google Gemini.
- **Factory pattern:** `AuthorFactory` centralizes the creation and retrieval of author types.
- **Many-to-many relationships:** questions can be associated with multiple tags.

## Project Structure

```text
src/tp2_is1/
├── models/       # SQLAlchemy models
├── routes/       # Flask blueprints and HTTP endpoints
├── services/     # Application services and business logic
│   └── llm/      # AI provider strategies
├── templates/    # Jinja2 templates
├── static/       # CSS and JavaScript assets
├── app.py
├── config.py
└── extensions.py

doc/              # UML diagrams and project documentation
tests/            # Test suite (under development)
```

## Running Locally

The project uses [uv](https://docs.astral.sh/uv/) for Python dependency management.

Clone the repository and install dependencies:

```bash
git clone https://github.com/FedeTejada/tp2_is1.git
cd tp2_is1
uv sync
```

The development configuration uses SQLite and enables demo data seeding. AI-generated answers require a valid API key for the selected provider. The application reads the provider and credentials from environment variables:

- `LLM_PROVIDER`: `openai` or `gemini`
- `OPENAI_API_KEY`: OpenAI API key
- `GEMINI_API_KEY`: Google Gemini API key

The Flask entry point is `src/tp2_is1/app.py`. The project is an academic snapshot and may require additional setup or fixes before it can be run in a new environment.

## Academic Context

This project was developed as a collaborative learning exercise for the Software Engineering course at UNRC. It provided practical experience with web application development, object-oriented design, relational modeling, application structure, and integration with external AI services.

---

*Completed academic project — development currently paused.*
