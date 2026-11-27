# Документация Pinterest

В этой папке находится пользовательская и API-документация по приложению Pinterest.

## Инструменты

- **Разметка:** Markdown.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.

---

## Содержание раздела

### 1. Пользовательская документация

- **[Создание доски и сохранение пина](userguide-create-board-save-pin.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы.

---

### 2. API-документация

#### 2.1. REST API

- **[Создание доски](restapi-create-board-post.md)** — описание метода `POST`.
- **[Удаление пина с доски](restapi-delete-pin-delete.md)** — описание метода `DELETE`.
- **[Получение списка пинов на доске](restapi-get-pins-get.md)** — описание метода `GET`.
- **[Обновление доски](restapi-update-board-patch.md)** — описание метода `PATCH`.

#### 2.2. OpenAPI 3.0

- **[Cоздание доски](openapi-create-board-post.yaml)** — описание метода `POST /v5/boards` в формате `YAML`.
- **[Удаление пина с доски](openapi-delete-pin-delete.yaml)** — описание метода `DELETE /v5/boards/{board_id}/pins/{pin_id}` в формате `YAML`.
- **[Получение списка пинов на доске](openapi-get-pins-get.yaml)** — описание метода `GET /v5/boards/{board_id}/pins` в формате `YAML`.
- **[Обновление доски](openapi-update-board-patch.yaml)** — описание метода `PATCH /v5/boards/{board_id}` в формате `YAML`.
