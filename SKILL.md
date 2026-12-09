---
name: kvantora-api-integration
description: Выбор модели в каталоге Квантора и настройка OpenAI-совместимого клиента для Kvantora API.
---

# Подключение Kvantora API

1. Определите нужную операцию. Откройте [каталог](https://kvantora.ai/models) или запросите `GET /v1/models` с ключом, которому разрешено чтение.
2. Возьмите точный публичный ID из поля `id`. Проверьте `availability.operations[].enabled` и `api_path` для операции. [Справочник каталога](https://docs.kvantora.ai/models.md)
3. Настройте клиент с базовым URL `https://api.kvantora.ai/v1`. Ключ передавайте из серверного окружения. Проверьте права ключа и параметры клиента. [Быстрый старт](https://docs.kvantora.ai/quickstart.md) · [Совместимость](https://docs.kvantora.ai/compatibility.md)
4. Подготовьте текстовый запрос и оцените его через `POST /v1/chat/quote`. До платного запуска сообщите о возможном списании и проверьте разрешение пользователя. Для повтора сохраните исходные тело запроса и `Idempotency-Key`. [Биллинг](https://docs.kvantora.ai/billing.md) · [Ошибки и повторы](https://docs.kvantora.ai/errors.md)

Передайте пользователю публичный ID, операцию, endpoint и нужные права ключа. Сам ключ хранится в серверном окружении. Для схемы HTTP используйте [OpenAPI](https://docs.kvantora.ai/openapi.yaml).
