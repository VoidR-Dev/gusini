## Описание проекта
BitrixAPI Helper — это Telegram-бот, предназначенный для помощи разработчикам,
работающим с API Bitrix24.  
Бот принимает вопросы пользователей, обрабатывает их с помощью Yandex Assistant
и возвращает ответы, основанные на документации Bitrix24.

Проект разработан в рамках учебной практики.

## Используемые технологии

- Python 3.12
- Telegram Bot API (`python-telegram-bot`)
- PostgreSQL
- SQLAlchemy (ORM)
- Yandex Assistant API
- python-dotenv

## Структура проекта

gusini/
├── app/
│   ├── main.py
│   ├── assistant/
│   │   └── yandex_assistant.py
│   ├── database/
│   │   ├── db.py
│   │   ├── models.py
│   │   └── crud.py
│   ├── rag/
│   │   └── bitrix_rag.py
│
├── .env.example
├── .gitignore
├── requirements.txt
├── README.md