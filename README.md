# fastapi-devops-rockNroll

Учебный проект по дисциплине «Администрирование, сопровождение и DevOps».

## Стек
- Python 3.11
- FastAPI
- GitHub Actions (CI)

## Запуск
pip install -r requirements.txt
uvicorn main:app --reload

## CI
При каждом push в ветку main GitHub Actions автоматически проверяет импорт приложения и доступность эндпоинта /health.
