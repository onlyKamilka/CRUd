## Проект «Библиотека» (Django)

Документация и краткие инструкции по запуску проекта локально.

### Описание

Веб‑приложение для учёта книг в библиотеке. Важные особенности:

- HTML‑интерфейс (страницы) для управления сущностью Book (книги).
- JSON REST API для управления сущностью Author (авторы).
- В качестве основной СУБД используется PostgreSQL.

### Структура проекта (основные файлы)

- `library_project/` — Django проект.
  - `settings.py` — конфигурация, подключение к БД через переменные окружения.
- `library/` — Django приложение с моделями, views, templates и миграциями.
  - `models.py` — `Author`, `Genre`, `Book` (в `Book`: `title`, `author` (FK, SET_NULL), `isbn` (unique), `publication_year`, `genres` (CharField CSV), `co_authors` (CharField CSV), `summary`).
  - `views.py` — CBV для Book (HTML) и JSON API для Author.
  - `templates/library/` — шаблоны для страниц работы с книгами.

### Требования

- Python 3.11+
- PostgreSQL
- pip-пакеты в `requirements.txt`

### Быстрая инструкция по запуску (Windows PowerShell)

1. Клонируйте/откройте проект в каталоге.

2. Установите зависимости:

```powershell
python -m pip install -r requirements.txt
```

3. Подготовьте PostgreSQL:

- Создайте роль/пользователя и базу данных (пример SQL). Откройте PowerShell и выполните (если `psql` в PATH) или используйте pgAdmin/инструмент по выбору.

Если у вас нет `psql` в PATH, можно запустить psql.exe из каталога установки PostgreSQL.

4. Установите переменные окружения для Django (в текущей сессии PowerShell).

5. Выполните миграции:

```powershell
python manage.py migrate
```

6. Создайте суперпользователя (для доступа в Django Admin):

```powershell
python manage.py createsuperuser
```

7. (Опционально) Создать демо‑данные — в проекте есть скрипт/ORM‑вызовы; можно выполнить через `manage.py shell` или использовать веб‑интерфейс администратора.

8. Запустите dev сервер:

```powershell
python manage.py runserver 0.0.0.0:8000
```

Откройте в браузере:

- HTML интерфейс для книг: http://127.0.0.1:8000/books/
- JSON API авторов: http://127.0.0.1:8000/authors/

### Маршруты и API

Книги (возвращают HTML):

- GET /books/ — список всех книг (страница)
- GET /books/new/ — форма добавления новой книги
- POST /books/new/ — обработка формы и создание
- GET /books/<id>/ — страница с деталями и формой редактирования
- POST /books/<id>/ — обновление книги (через форму)
- DELETE /books/<id>/ — удалить книгу (кнопка на странице отправляет DELETE запрос через JS)

Авторы (JSON API):

- GET /authors/ — массив всех авторов (JSON)
- POST /authors/ — создать автора; принимает JSON, возвращает созданный объект
- GET /authors/<id>/ — получить автора (JSON)
- PUT /authors/<id>/ — заменить/обновить автора (JSON)
- DELETE /authors/<id>/ — удалить автора
