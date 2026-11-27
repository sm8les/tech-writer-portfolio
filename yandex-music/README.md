# Документация Яндекс Музыки

В этой папке находится пользовательская и API-документация по приложению Яндекс Музыка.

## Инструменты

- **Разметка:** Markdown, Mermaid.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.

---

## Содержание раздела

### 1. Пользовательская документация

- **[Создание плейлиста](userguide-create-playlist.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии.
- **[Загрузка трека в плейлист](userguide-add-track.md)** — пошаговая инструкция для компьютерной версии, частые вопросы, проблемы и решения, блок-схема.

---

### 2. API-документация

#### 2.1. REST API

- **[Создание плейлиста](restapi-create-playlist-post.md)** — описание метода `POST` с таблицами заголовков, параметров тела запроса, примерами JSON и кодами ответов сервера.
- **[Удаление трека из плейлиста](restapi-delete-track-delete.md)** — описание метода `DELETE`.
- **[Получение списка треков в плейлисте](restapi-get-tracks-get.md)** — описание метода `GET`.
- **[Обновление плейлиста](restapi-update-playlist-patch.md)** — описание метода `PATCH`.

#### 2.2. OpenAPI 3.0

- **[Создание плейлиста](openapi-create-playlist-post.yaml)** — описание метода `POST /v1/playlists` в формате `YAML`.
- **[Удаление трека из плейлиста](openapi-delete-track-delete.yaml)** — описание метода `DELETE /v1/playlists/{playlist_id}/tracks/{track_id}` в формате `YAML`.
- **[Получение списка треков в плейлисте](openapi-get-tracks-get.yaml)** — описание метода `GET /v1/playlists/{playlist_id}/tracks` в формате `YAML`.
- **[Обновление плейлиста](openapi-update-playlist-patch.yaml)** — описание метода `PATCH /v1/playlists/{playlist_id}` в формате `YAML`.





