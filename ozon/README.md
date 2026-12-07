# Документация Ozon

В этой папке находится пользовательская и API-документация по приложению Ozon.

## Инструменты

- **Разметка:** Markdown, Mermaid.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.

---

## Содержание раздела

### 1. Пользовательская документация

- **[Добавление товара в избранное и создание подборки](userguide-favorites.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения, блок-схема.

---

### 2. API-документация

#### 2.1. REST API

- **[Добавление товара в избранное](restapi-add-favorites-post.md)** — описание метода `POST`.
- **[Удаление товара из избранного](restapi-delete-favorites-delete.md)** — описание метода `DELETE`.
- **[Получение списка товаров в избранном](restapi-get-favorites-get.md)** — описание метода `GET`.
- **[Обновление подборки избранного](restapi-update-collection-patch.md)** — описание метода `PATCH`.

#### 2.2. OpenAPI 3.0

- **[Добавление товара в избранное](openapi-add-favorites-post.yaml)** — описание метода `POST /v1/favorites`.
- **[Удаление товара из избранного](openapi-delete-favorites-delete.yaml)** — описание метода `DELETE /v1/favorites/{product_id}` в формате `YAML`.
- **[Получение списка товаров в избранном](openapi-get-favorites-get.yaml)** — описание метода `GET /v1/favorites` в формате `YAML`.
- **[Обновление подборки избранного](openapi-update-collection-patch.yaml)** — описание метода `PATCH /v1/favorites/collections/{collection_id}` в формате `YAML`.
