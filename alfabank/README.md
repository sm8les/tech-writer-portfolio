# Документация Альфа-Банка

В этой папке находится пользовательская и API-документация по приложению Альфа Банк.

## Инструменты

- **Разметка:** Markdown.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.

---

## Содержание раздела

### 1. Пользовательская документация

- пока нет.

---

### 2. API-документация

#### 2.1. REST API

- **[Создание перевода по номеру телефона](restapi-create-transfer-post.md)** — описание метода `POST`.
- **[Получение истории операций по карте](restapi-get-card-transactions-get.md)** — описание метода `GET`.
- **[Обновление лимита на онлайн-покупки в день](restapi-update-card-limits-patch.md)** — описание метода `PATCH`.

#### 2.2. OpenAPI 3.0

- **[Создание перевода по номеру телефона](openapi-create-transfer-post.yaml)** — описание метода `POST /v1/transfers` в формате `YAML`.
- **[Получение истории операций по карте](openapi-get-card-transactions-get.yaml)** — описание метода `GET /v1/cards/{card_id}/transactions` в формате `YAML`.
- **[Обновление лимита на онлайн-покупки в день](openapi-update-card-limits-patch.yaml)** — описание метода `PATCH /v1/cards/{card_id}/limits` в формате `YAML`.
