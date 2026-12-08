# Документация Кинопоиска

В этой папке находится пользовательская и API-документация по приложению Кинопоиск.

## Инструменты

- **Разметка:** Markdown, Mermaid.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.

---

## Содержание раздела

### 1. Пользовательская документация

- **[Добавление фильма в папку и выставление оценки](userguide-folders-raiting.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения, блок-схема.
- **[Создание папки](userguide-create-folder.md)** — пошаговая инструкция для компьютерной версии.

---

### 2. API-документация

#### 2.1. REST API

- **[Добавление фильма в папку](restapi-add-folder-movie-post.md)** — описание метода `POST`.
- **[Удаление фильма из папки](restapi-delete-folder-movie-delete.md)** — описание метода `DELETE`.
- **[Получение списка фильмов в папке](restapi-get-folder-movies-get.md)** — описание метода `GET`.
- **[Обновление оценки и статуса просмотра фильма](restapi-update-movie-status-patch.md)** — описание метода `PATCH`.

#### 2.2. OpenAPI 3.0

- **[Добавление фильма в папку](openapi-add-folder-movie-post.yaml)** — описание метода `POST /v1/folders/{folder_id}/movies` в формате `YAML`.
- **[Удаление фильма из папки](openapi-delete-folder-movie-delete.yaml)** — описание метода `DELETE /v1/folders/{folder_id}/movies/{movie_id}` в формате `YAML`.
- **[Получение списка фильмов в папке](openapi-get-folder-movies-get.yaml)** — описание метода `GET /v1/folders/{folder_id}/movies` в формате `YAML`.
- **[Обновление оценки и статуса просмотра фильма](openapi-update-movie-status-patch.yaml)** — описание метода `PATCH /v1/movies/{movie_id}/status` в формате `YAML`.
