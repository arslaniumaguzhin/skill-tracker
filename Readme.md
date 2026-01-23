# Skill Tracker

Skill Tracker — учебный pet-проект для отслеживания целей обучения, прогресса и активности.

Проект разрабатывается в образовательных целях:
- Backend: FastAPI + SQLAlchemy
- Frontend: Vue
- DB: PostgreSQL
- Инфраструктура: Docker, Docker Compose

## 🚀 Возможности (MVP)
- Регистрация и авторизация пользователей
- Создание целей обучения
- Разбиение целей на этапы и задачи
- Отметка выполненных задач
- Подсчёт прогресса по целям

## 🧱 Технологический стек

### Backend
- Python 3.11
- FastAPI
- SQLAlchemy
- Alembic
- PostgreSQL
- Pytest

### Frontend
- Vue 3
- Vite
- Axios

### DevOps / Infra
- Docker
- Docker Compose
- GitHub Actions (CI)

## 📁 Структура проекта

```text
skill-tracker/
├─ backend/
│  ├─ app/
│  │  ├─ main.py
│  │  ├─ models.py
│  │  └─ settings.py
│  ├─ tests/
│  ├─ requirements.txt
│  └─ Dockerfile
├─ frontend/
├─ docs/
│  └─ getting-started.md
├─ docker-compose.yml
└─ README.md
