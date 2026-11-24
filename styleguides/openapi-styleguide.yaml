openapi: 3.0.3
info:
  title: Название API
  version: 1.0.0
  description: >
    Краткое описание назначения API.
servers:
 - url: http://example.com
paths:
  /resources:
    get:
      summary: Получить список объектов
      description: Возвращает список всех доступных объектов.
      security:
       - bearerAuth: []
      responses:
        '200':
          description: Список успешно получен.
          content:
            application/json:
              schema:
                type: array
                items:
                  $ref: '#/components/schemas/ResourceResponse'
        '401':
          description: Не передан или недействителен токен авторизации.
    post:
      summary: Создать новый объект
      description: Создает новый объект в системе.
      security:
       - bearerAuth: []
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/CreateResourceRequest'
      responses:
        '201':
          description: Объект успешно создан
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ResourceResponse'
        '400':
          description: Ошибка валидации данных
        '401':
          description: Не передан или недействителен токен авторизации
  /resources/{id}:
    patch:
      summary: Частично обновить объект
      description: Обновляет указанные поля существующего объекта.
      security:
       - bearerAuth: []
      parameters:
       - name: id
         in: path
         required: true
         description: Уникальный идентификатор объекта
         schema:
           type: integer
      requestBody:
        required: true
        content:
          application/json:
            schema:
              $ref: '#/components/schemas/UpdateResourceRequest'
      responses:
        '200':
          description: Объект успешно обновлен
          content:
            application/json:
              schema:
                $ref: '#/components/schemas/ResourceResponse'
        '400':
          description: Ошибка валидации данных
        '401':
          description: Не передан или недействителен токен авторизации
        '404':
          description: Объект с указанным ID не найден
    delete:
      summary: Удалить объект
      description: Удаляет объект по его идентификатору.
      security:
       - bearerAuth: []
      parameters:
       - name: id
         in: path
         required: true
         description: Уникальный идентификатор объекта
         schema:
           type: integer
      responses:
        '204':
          description: Объект успешно удален (тело ответа отсутствует)
        '401':
          description: Не передан или недействителен токен авторизации
        '404':
          description: Объект с указанным ID не найден
components:
  securitySchemes:
    bearerAuth:
      type: http
      scheme: bearer
  schemas:
    CreateResourceRequest:
      type: object
      required:
       - title
      properties:
        title:
          type: string
          example: Пример названия
    UpdateResourceRequest:
      type: object
      properties:
        title:
          type: string
          example: Новое название
    ResourceResponse:
      type: object
      properties:
        id:
          type: integer
          example: 1
        title:
          type: string
          example: Пример названия
        
    
# ==============================================
# ШПАРГАЛКА: Дополнительные виды параметров (при необходимости вставить в метод перед responses) 
# ==============================================
# parameters: 
# - name: limit 
#   in: query 
#   required: false
#   description: Количество элементов на странице 
#   schema:
#     type: integer 
#   
# ==============================================
# - name: Accept-Language 
#   in: header 
#   required: false
#   description: Язык ответа сервера 
#   schema: 
#     type: string 
