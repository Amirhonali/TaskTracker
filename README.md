# 🧠 Task Tracker API (FastAPI + PostgreSQL)

Task Tracker — это REST API-сервис для управления пользователями и задачами, созданный с использованием **FastAPI** и **PostgreSQL**.  
Реализована регистрация, авторизация по JWT и CRUD для задач.

---

## 🚀 Технологии

- **Python 3.13**
- **FastAPI**
- **PostgreSQL**
- **SQLAlchemy**
- **Pydantic v2**
- **JWT (python-jose)**
- **Passlib (bcrypt)**

---

## ⚙️ Установка и запуск

### 1️⃣ Клонировать репозиторий
```bash
git clone https://github.com/Amirhonali/TaskTracker.git
cd task-tracker
```
---

### 2️⃣ Создать и активировать виртуальное окружение
```bash
python -m venv venv
source venv/bin/activate  # Mac/Linux
venv\Scripts\activate     # Windows
```

---
### 3️⃣ Установить зависимости
```bash
pip install -r requirements.txt
```
---
### 4️⃣ Настроить .env файл
```apex
DATABASE_URL=postgresql://postgres:yourpassword@localhost:5432/task_tracker
SECRET_KEY=your-secret-key
ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=30
```

---

### 5️⃣ Применить миграции (если нужно)
```bash
python -m app.main
```

---

### 6️⃣ Запустить сервер
```bash
uvicorn app.main:app --reload
```

---

## 📡 Эндпоинты
Метод

- **POST /auth/register Регистрация нового пользователя**
- **POST /auth/login Авторизация, получение JWT токена**
- **GET /tasks/ Получить все задачи (требует токен)***
- **POST /tasks/ Создать новую задачу**
- **PUT /tasks/{id} Обновить задачу**
- **DELETE /tasks/{id} Удалить задачу**
