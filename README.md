# Лабораторная работа #5: Django REST Framework - Микросервисы для анализа голосований

## Описание проекта

Проект представляет собой систему голосований с микросервисной архитектурой для анализа результатов. Состоит из двух основных приложений:

1. **polls** - основное приложение для создания и управления голосованиями
2. **poll_analytics** - микросервисы для анализа и статистики голосований

## Функционал микросервисов

Реализовано 4 микросервиса:

### 1. Статистика по голосованиям (`/api/analytics/polls/<poll_id>/statistics/`)
- Агрегирует данные о голосах
- Возвращает общее количество голосов
- Количество голосов на каждый вариант ответа
- Процентное соотношение голосов

### 2. Сортировка и фильтрация (`/api/analytics/polls/`)
- Сортировка по дате проведения
- Сортировка по популярности (количество голосов)
- Фильтрация по дате начала и окончания
- Поиск по тексту вопроса

### 3. Графики и диаграммы (`/api/analytics/polls/<poll_id>/chart/`)
- Создает столбчатую диаграмму с результатами
- Сохраняет в формат PNG и кодирует в base64
- Возвращает данные в JSON-ответе
- Отображается динамически на странице поиска

### 4. Экспорт данных (`/api/analytics/polls/<poll_id>/export/`)
- Экспорт в CSV формат
- Экспорт в JSON формат
- Включает все статистические данные

## Установка и запуск

1. Создайте виртуальное окружение:
```bash
python -m venv venv
source venv/bin/activate  # Linux/Mac
# или
venv\Scripts\activate  # Windows
```

2. Установите зависимости:
```bash
pip install -r requirements.txt
```

3. Примените миграции:
```bash
python manage.py makemigrations
python manage.py migrate
```

4. Создайте суперпользователя (опционально):
```bash
python manage.py createsuperuser
```

5. Создайте тестовые данные (опционально):
```bash
python manage.py create_sample_data
```

6. Запустите сервер разработки:
```bash
python manage.py runserver
```

## Использование

### Страницы приложения:
- `/` - список всех голосований
- `/search/` - поиск голосований и просмотр статистики
- `/admin/` - административная панель Django

### API Endpoints:

#### Статистика по голосованию
```
GET /api/analytics/polls/<poll_id>/statistics/
```

#### Список голосований с фильтрацией
```
GET /api/analytics/polls/?date_from=2024-01-01&date_to=2024-12-31&sort_by=popularity&order=desc
```

Параметры:
- `date_from` - дата начала (YYYY-MM-DD)
- `date_to` - дата окончания (YYYY-MM-DD)
- `search` - поиск по тексту вопроса
- `sort_by` - поле сортировки: `date`, `popularity`, `votes`
- `order` - порядок: `asc`, `desc`

#### График результатов
```
GET /api/analytics/polls/<poll_id>/chart/
```

#### Экспорт данных
```
GET /api/analytics/polls/<poll_id>/export/?format=csv
GET /api/analytics/polls/<poll_id>/export/?format=json
```

## Структура проекта

```
.
├── config/              # Настройки Django проекта
├── polls/               # Приложение голосований
│   ├── models.py       # Модели Poll, Choice, Vote
│   ├── views.py        # Представления
│   └── urls.py         # URL маршруты
├── poll_analytics/      # Микросервисы аналитики
│   ├── views.py        # API views для всех микросервисов
│   └── urls.py         # API маршруты
├── templates/           # HTML шаблоны
│   ├── base.html
│   └── polls/
│       ├── poll_list.html
│       └── poll_search.html
├── manage.py
├── requirements.txt
└── README.md
```

## Особенности реализации

- Все голосования анонимные (авторизация не требуется)
- Использование Django REST Framework для API
- Динамическое отображение статистики через JavaScript
- Визуализация данных с помощью matplotlib
- Поддержка экспорта в различные форматы

## Решение проблем

### Ошибка загрузки статистики

Если возникает ошибка "Ошибка загрузки статистики":

1. **Проверьте, что миграции применены:**
   ```bash
   python manage.py migrate
   ```

2. **Проверьте, что в базе данных есть голосования:**
   - Зайдите в админ-панель: http://localhost:8000/admin/
   - Или создайте тестовые данные: `python manage.py create_sample_data`

3. **Проверьте консоль браузера (F12):**
   - Откройте вкладку Console для просмотра деталей ошибки
   - Проверьте вкладку Network для просмотра HTTP запросов

4. **Проверьте, что сервер запущен:**
   ```bash
   python manage.py runserver
   ```

5. **Проверьте URL вручную:**
   - Откройте в браузере: http://localhost:8000/api/analytics/polls/1/statistics/
   - Должен вернуться JSON с данными статистики

## Примеры использования API

### Получить статистику по голосованию:
```bash
curl http://localhost:8000/api/analytics/polls/1/statistics/
```

### Получить график:
```bash
curl http://localhost:8000/api/analytics/polls/1/chart/
```

### Экспортировать в CSV:
```bash
curl http://localhost:8000/api/analytics/polls/1/export/?format=csv -o statistics.csv
```

### Экспортировать в JSON:
```bash
curl http://localhost:8000/api/analytics/polls/1/export/?format=json -o statistics.json
```

