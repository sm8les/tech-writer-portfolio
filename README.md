# Портфолио технического писателя — Олеся (sm8les)

В этом репозитории собраны практические работы по созданию и рефакторингу пользовательской и API-документации, созданию блок-схем, оформлению скриншотов и разработке стайлгайдов.

## Инструменты

- **Разметка:** Markdown, Mermaid.
- **Редакторы:** VS Code.
- **Скриншоты:** Figma.
- **Контроль версий:** Git, GitHub.
- **API-документация:** OpenAPI 3.0, Swagger Editor, Swagger UI.

---

## Содержание портфолио

### Продуктовая документация

#### 1. Документация Альфа-Банка

Пользовательская документация:

- **[Перевод по номеру телефона через СБП](alfabank/userguide-sbp-transfer.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения.

REST API:

- **[Создание перевода по номеру телефона](alfabank/restapi-create-transfer-post.md)** — описание метода `POST`.
- **[Получение истории операций по карте](alfabank/restapi-get-card-transactions-get.md)** — описание метода `GET`.
- **[Обновление лимита на онлайн-покупки в день](alfabank/restapi-update-card-limits-patch.md)** — описание метода `PATCH`.

OpenAPI 3.0:

- **[Создание перевода по номеру телефона](alfabank/openapi-create-transfer-post.yaml)** — описание метода `POST /v1/transfers` в формате `YAML`.
- **[Получение истории операций по карте](alfabank/openapi-get-card-transactions-get.yaml)** — описание метода `GET /v1/cards/{card_id}/transactions` в формате `YAML`.
- **[Обновление лимита на онлайн-покупки в день](alfabank/openapi-update-card-limits-patch.yaml)** — описание метода `PATCH /v1/cards/{card_id}/limits` в формате `YAML`.

---

#### 2. Документация Кинопоиска

Пользовательская документация:

- **[Добавление фильма в папку и выставление оценки](kinopoisk/userguide-folders-raiting.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения, блок-схема.
- **[Создание папки](kinopoisk/userguide-create-folder.md)** — пошаговая инструкция для компьютерной версии.

REST API:

- **[Добавление фильма в папку](kinopoisk/restapi-add-folder-movie-post.md)** — описание метода `POST`.
- **[Удаление фильма из папки](kinopoisk/restapi-delete-folder-movie-delete.md)** — описание метода `DELETE`.
- **[Получение списка фильмов в папке](kinopoisk/restapi-get-folder-movies-get.md)** — описание метода `GET`.
- **[Обновление оценки и статуса просмотра фильма](kinopoisk/restapi-update-movie-status-patch.md)** — описание метода `PATCH`.

OpenAPI 3.0:

- **[Добавление фильма в папку](kinopoisk/openapi-add-folder-movie-post.yaml)** — описание метода `POST /v1/folders/{folder_id}/movies` в формате `YAML`.
- **[Удаление фильма из папки](kinopoisk/openapi-delete-folder-movie-delete.yaml)** — описание метода `DELETE /v1/folders/{folder_id}/movies/{movie_id}` в формате `YAML`.
- **[Получение списка фильмов в папке](kinopoisk/openapi-get-folder-movies-get.yaml)** — описание метода `GET /v1/folders/{folder_id}/movies` в формате `YAML`.
- **[Обновление оценки и статуса просмотра фильма](kinopoisk/openapi-update-movie-status-patch.yaml)** — описание метода `PATCH /v1/movies/{movie_id}/status` в формате `YAML`.

---

#### 3. Документация Ozon

Пользовательская документация:

- **[Добавление товара в избранное и создание подборки](ozon/userguide-favorites.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения, блок-схема.

REST API:

- **[Добавление товара в избранное](ozon/restapi-add-favorites-post.md)** — описание метода `POST`.
- **[Удаление товара из избранного](ozon/restapi-delete-favorites-delete.md)** — описание метода `DELETE`.
- **[Получение списка товаров в избранном](ozon/restapi-get-favorites-get.md)** — описание метода `GET`.
- **[Обновление подборки избранного](ozon/restapi-update-collection-patch.md)** — описание метода `PATCH`.

OpenAPI 3.0:

- **[Добавление товара в избранное](ozon/openapi-add-favorites-post.yaml)** — описание метода `POST /v1/favorites`.
- **[Удаление товара из избранного](ozon/openapi-delete-favorites-delete.yaml)** — описание метода `DELETE /v1/favorites/{product_id}` в формате `YAML`.
- **[Получение списка товаров в избранном](ozon/openapi-get-favorites-get.yaml)** — описание метода `GET /v1/favorites` в формате `YAML`.
- **[Обновление подборки избранного](ozon/openapi-update-collection-patch.yaml)** — описание метода `PATCH /v1/favorites/collections/{collection_id}` в формате `YAML`.

---

#### 4. Документация Pinterest

Пользовательская документация:

- **[Создание доски и сохранение пина](pinterest/userguide-create-board-save-pin.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы.

REST API:

- **[Создание доски](pinterest/restapi-create-board-post.md)** — описание метода `POST`.
- **[Удаление пина с доски](pinterest/restapi-delete-pin-delete.md)** — описание метода `DELETE`.
- **[Получение списка пинов на доске](pinterest/restapi-get-pins-get.md)** — описание метода `GET`.
- **[Обновление доски](pinterest/restapi-update-board-patch.md)** — описание метода `PATCH`.

OpenAPI 3.0:

- **[Создание доски](pinterest/openapi-create-board-post.yaml)** — описание метода `POST /v5/boards` в формате `YAML`.
- **[Удаление пина с доски](pinterest/openapi-delete-pin-delete.yaml)** — описание метода `DELETE /v5/boards/{board_id}/pins/{pin_id}` в формате `YAML`.
- **[Получение списка пинов на доске](pinterest/openapi-get-pins-get.yaml)** — описание метода `GET /v5/boards/{board_id}/pins` в формате `YAML`.
- **[Обновление доски](pinterest/openapi-update-board-patch.yaml)** — описание метода `PATCH /v5/boards/{board_id}` в формате `YAML`.

---

#### 5. Документация ВКонтакте

Пользовательская документация:

- **[Отложенная публикация записи на стене ВКонтакте](vk/userguide-scheduled-posts.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии, частые вопросы, проблемы и решения.

REST API:

- **[Создание записи на стене](vk/restapi-create-wall-entry-post.md)** — описание метода `POST`.

OpenAPI 3.0:

- **[Создание записи на стене](vk/openapi-create-wall-entry-post.yaml)** — описание метода `POST /v1/walls/{owner_id}/posts`. в формате `YAML`.

---

#### 6. Документация Яндекс Музыки

Пользовательская документация:

- **[Создание плейлиста](yandex-music/userguide-create-playlist.md)** — пошаговая инструкция для мобильного приложения и компьютерной версии.
- **[Загрузка трека в плейлист](yandex-music/userguide-add-track.md)** — пошаговая инструкция с предусловиями, частыми вопросами, проблемами и решениями и блок-схемой.

REST API:

- **[Создание плейлиста](yandex-music/restapi-create-playlist-post.md)** — описание метода `POST`.
- **[Удаление трека из плейлиста](yandex-music/restapi-delete-track-delete.md)** — описание метода `DELETE`.
- **[Получение списка треков в плейлисте](yandex-music/restapi-get-tracks-get.md)** — описание метода `GET`.
- **[Обновление плейлиста](yandex-music/restapi-update-playlist-patch.md)** — описание метода `PATCH`.

OpenAPI 3.0:

- **[Создание плейлиста](yandex-music/openapi-create-playlist-post.yaml)** — описание метода `POST /v1/playlists` в формате `YAML`.
- **[Удаление трека из плейлиста](yandex-music/openapi-delete-track-delete.yaml)** — описание метода `DELETE /v1/playlists/{playlist_id}/tracks/{track_id}` в формате `YAML`.
- **[Получение списка треков в плейлисте](yandex-music/openapi-get-tracks-get.yaml)** — описание метода `GET /v1/playlists/{playlist_id}/tracks` в формате `YAML`.
- **[Обновление плейлиста](yandex-music/openapi-update-playlist-patch.yaml)** — описание метода `PATCH /v1/playlists/{playlist_id}` в формате `YAML`.

---

### Рефакторинг

- **[Wildberries: отмена заказа и статусы доставки](refactoring/faq-wb.md)** — рефакторинг реального текста справки: устранение канцелярита, разделение инструкции для сайта и приложения, блок-схема.

---

### Стайлгайды

- **[Текстовый стайлгайд](styleguides/text-styleguide.md)** — стандарты оформления документации.
- **[Стайлгайд для скриншотов](styleguides/visual-styleguide.md)** — стандарты подготовки скриншотов в Figma.
- **[Стайлгайд REST API](styleguides/restapi-styleguide.md)** — шаблон заполнения инструкции REST API.
- **[Стайлгайд OpenAPI](styleguides/openapi-styleguide.yaml)** — шаблон заполнения инструкции OpenAPI.
- **[Глоссарий](styleguides/glossary.md)** — локальный глоссарий терминов.
