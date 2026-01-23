# Getting Started

Данный документ описывает, как запустить проект **Skill Tracker** локально для разработки.

---

## 🔧 Требования

Перед началом убедитесь, что у вас установлено:

- Git
- Docker
- Docker Compose
- Python 3.11+
- Node.js 18+

Рекомендуемый способ запуска проекта — **через Docker**, так как он обеспечивает одинаковое окружение для всех участников.

---

## 📥 Клонирование репозитория

```bash
git clone <URL_репозитория>
cd skill-tracker


🐳 Запуск проекта через Docker (рекомендуется)

Из корня проекта выполните команду:

docker compose up --build

🧠 Локальный запуск backend (без Docker)

Используйте этот способ, если необходимо запускать backend напрямую (например, для отладки).

1. Перейдите в папку backend
cd backend

2. Создайте виртуальное окружение
python -m venv .venv

3. Активируйте виртуальное окружение

Windows (PowerShell):

.\.venv\Scripts\Activate.ps1


Linux / macOS:

source .venv/bin/activate

4. Установите зависимости
pip install -r requirements.txt

5. Запустите backend
uvicorn app.main:app --reload


Backend будет доступен по адресу:
http://localhost:8000

🗄️ База данных и миграции

Для управления схемой базы данных используется Alembic.

Применить все миграции:

alembic upgrade head


Создать новую миграцию:

alembic revision --autogenerate -m "описание изменений"

🧪 Тестирование

Для запуска backend-тестов выполните:

pytest

⚠️ Полезные замечания

Папка .venv не должна добавляться в git

Переменные окружения будут храниться в файле .env (будет добавлено позже)

Разработка ведётся через feature-ветки и Pull Request’ы

Если что-то не запускается — проверьте версии Python/Docker и логи контейнеров