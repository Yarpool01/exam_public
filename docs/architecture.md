# Карта приложения

Это система контрольных работ с двумя ролями. Преподаватель создаёт дисциплины,
работы и вопросы, прикладывает материалы и проверяет ответы. Студент выбирает
дисциплину, выполняет работу и получает оценку от 2 до 5.

Проект состоит из React-клиента и одного Django-приложения с REST API.
Сейчас данные хранятся в SQLite, а файлы - в локальном каталоге `backend/media/`.

## 1. Общая карта

```mermaid
flowchart LR
    Teacher["Преподаватель"]
    Student["Студент"]

    subgraph Frontend["Frontend: React и TypeScript"]
        TeacherUI["Дисциплины, работы,<br/>студенты и проверка"]
        StudentUI["Статистика, экзамен<br/>и результаты"]
        QuestionsUI["Вопросы, визуальный редактор,<br/>Markdown и вложения"]
        HTTP["API-модули и Axios<br/>Сессии в localStorage"]
        TeacherUI --> QuestionsUI
        StudentUI --> QuestionsUI
        TeacherUI --> HTTP
        StudentUI --> HTTP
        QuestionsUI --> HTTP
    end

    subgraph Backend["Backend: Django REST Framework"]
        Views["views и permissions<br/>Обработчики и доступ"]
        Serializers["serializers<br/>Проверка и преобразование данных"]
        Services["services<br/>Работы, попытки и файлы"]
        Scoring["scoring<br/>Баллы и оценка"]
        Models["models<br/>Модели Django ORM"]
        Views --> Serializers
        Views --> Services
        Services --> Scoring
        Services --> Models
        Serializers --> Models
    end

    DB[("SQLite<br/>db.sqlite3")]
    Media["backend/media/<br/>Материалы и файлы ответов"]

    Teacher --> TeacherUI
    Student --> StudentUI
    HTTP -->|"HTTP /api/"| Views
    Models --> DB
    Services --> Media
    Views -->|"Скачивание и видео"| Media

    classDef accent fill:#f1edfc,stroke:#562dd2,color:#21163e
    class TeacherUI,StudentUI,QuestionsUI,HTTP,Views,Services,Scoring accent
```

Вход преподавателя использует Django-пользователя и API-токен. Студент сейчас
входит по отдельному токену модели `Student`;
## 2. Где находится код

| Область | Путь | Что искать |
|---|---|---|
| Маршруты и оформление | `frontend/src/app/` | `App.tsx`, guards, тема, сборка HTTP-клиентов |
| Дисциплины | `frontend/src/modules/disciplines/` | Панель преподавателя и запросы к дисциплинам |
| Создание работы | `frontend/src/modules/assignments/` | Страницы работ, `AssignmentForm`, проверки формы |
| Вопросы | `frontend/src/modules/questions/` | Отображение условия и поля разных типов вопросов |
| Редактор условий | `frontend/src/modules/questions/editor/` | Редактор, панели форматирования и диалоги |
| Прохождение работы | `frontend/src/modules/exam/` | Кабинет студента, несделанные работы, экзамен, таймер |
| Ручная проверка | `frontend/src/modules/attempts/` | Ответы и выставление итоговой оценки |
| Студенты и вход | `frontend/src/modules/students/`, `auth/` | Управление студентами, вход преподавателя |
| Общие клиентские части | `frontend/src/shared/` | Типы, HTTP и сессии, уведомления, скачивание |
| Настройки сервера | `backend/exam_system/` | Django settings, корневые URL, ASGI/WSGI |
| API | `backend/exam/views/`, `urls.py`, `permissions.py` | Обработчики запросов и правила доступа |
| Проверка данных | `backend/exam/serializers/` | Поля API, форматы файлов, пороги оценок |
| Прикладная логика | `backend/exam/services/` | `AttemptService`, авторизация, материалы, файловые ответы |
| Подсчёт оценки | `backend/exam/scoring/` | Реестр алгоритмов и перевод баллов в оценку |
| Данные | `backend/exam/models.py`, `migrations/` | Модели и история схемы базы |
| Проверки проекта | `check.ps1`, `backend/exam/test*.py`, `frontend/tests/` | Форматирование, линтеры, тесты и сборка |

## UML: основные сущности

Схема показывает основные поля и связи. Это не полный список столбцов базы.
`User` - стандартная модель Django, `Student` - отдельная модель студента.

```mermaid
classDiagram
    direction LR

    class User {
        username
    }
    class Discipline {
        name
        created_by
    }
    class Assignment {
        title
        time_limit
        grade3_threshold
        grade4_threshold
        grade5_threshold
        allowed_file_extensions
    }
    class Question {
        text
        text_format
        question_type
        difficulty
        correct_option_index
    }
    class QuestionMaterial {
        UUID id
        original_name
        kind
        file
    }
    class Student {
        name
        token
    }
    class ExamAttempt {
        answers_json
        started_at
        finished_at
        score
        max_score
        grade
        is_checked
    }
    class AttemptAnswerFile {
        original_name
        file
    }
    class ViolationLog {
        violation_type
        details
    }

    User "1" --> "0..*" Discipline : создаёт
    User "1" --> "0..*" Assignment : создаёт
    User "1" --> "0..*" QuestionMaterial : загружает
    Discipline "0..1" --> "0..*" Assignment : объединяет
    Assignment "1" *-- "0..*" Question : содержит
    Question "0..*" -- "0..*" QuestionMaterial : материалы условия
    Student "1" --> "0..*" ExamAttempt : выполняет
    Assignment "1" --> "0..*" ExamAttempt : попытки
    ExamAttempt "1" *-- "0..*" AttemptAnswerFile : файлы ответа
    Question "1" --> "0..*" AttemptAnswerFile : ответ на вопрос
    Student "1" --> "0..*" ViolationLog : события
    ExamAttempt "0..1" --> "0..*" ViolationLog : события попытки
```

## Как проходит контрольная

```mermaid
sequenceDiagram
    actor Student as Студент
    participant UI as React-клиент
    participant API as Django API
    participant Service as AttemptService
    participant DB as База данных
    actor Teacher as Преподаватель

    Student->>UI: Выбирает дисциплину и работу
    UI->>API: start_attempt
    API->>Service: start(student, assignment_id)
    Service->>DB: Найти активную попытку или создать новую
    DB-->>Service: Попытка и started_at
    Service-->>API: ExamAttempt
    API-->>UI: Данные попытки
    UI->>UI: Получить работу и вычислить остаток времени

    loop Пока студент отвечает
        Student->>UI: Выбор варианта или ввод текста
        Note over UI: Обычные ответы пока остаются в памяти вкладки
    end

    opt Файловый ответ
        UI->>API: upload_answer_file
        API->>DB: Метаданные файла и связь с попыткой
        Note over API: Сам файл сохраняется в backend/media/
    end

    Student->>UI: Сдать работу
    UI->>API: submit_attempt с ответами
    API->>Service: submit(student, attempt_id, answers)
    alt Все вопросы тестовые
        Service->>Service: Подсчитать взвешенные баллы и оценку 2..5
        Service->>DB: Сохранить grade и is_checked=true
    else Есть письменный ответ или файл
        Service->>DB: Сохранить сдачу, grade=null и is_checked=false
        Teacher->>API: grade с итоговой оценкой 2..5
        API->>Service: grade(attempt, grade)
        Service->>DB: Сохранить grade и is_checked=true
    end
    Student->>UI: Открывает результат
    UI->>API: Получить попытку
    API-->>UI: Оценка или статус проверки
```

Сложность имеет вес 1, 2 или 3 и применяется только к полностью тестовым работам.
Пороговые проценты задаёт преподаватель. При наличии письменного ответа или файла
итоговую оценку выставляет преподаватель.

Форматы вложений к условию не ограничены расширениями. Форматы файловых ответов
студента берутся из `Assignment.allowed_file_extensions`; пустой список означает
«разрешить любые форматы». Проверка выполняется на сервере.

## Что планируется

```mermaid
flowchart LR
    Auth["AuthService<br/>Вход"]
    Disciplines["Дисциплины"]
    Result["AttemptService._save_result<br/>Итоговая оценка"]
    Answers["Сданные ответы и файлы"]

    Moodle["Moodle"]
    Review["Фоновая проверка на признаки ИИ<br/>Отчёт преподавателю"]

    Auth -. "TODO: авторизация" .-> Moodle
    Moodle -. "TODO: импорт дисциплин" .-> Disciplines
    Result -. "TODO: выгрузка оценок" .-> Moodle
    Answers -. "TODO: анализ ответов" .-> Review

    classDef planned fill:#fafafa,stroke:#8b8499,color:#555,stroke-dasharray:5 5
    class Moodle,Review planned
```

| Направление | Точка расширения |
|---|---|
| Moodle: вход | `backend/exam/services/auth.py`, `TODO(moodle-auth)` |
| Moodle: дисциплины | `backend/exam/views/disciplines.py`, `TODO(moodle-courses)` |
| Moodle: оценки | `backend/exam/services/attempts.py`, `TODO(moodle-grades)` |
| Анализ ответов на ИИ | `backend/exam/services/attempts.py`, `TODO(ai-review)` |
