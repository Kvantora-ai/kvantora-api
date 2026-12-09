# Kvantora API

Квантора (Kvantora.ai) даёт доступ к моделям через единый API с оплатой в рублях. Для OpenAI-совместимого клиента используйте `https://api.kvantora.ai/v1`.

## Интеграция

1. Уточните операцию и выберите публичный ID из [каталога](https://kvantora.ai/models) или поля `id` ответа `GET /v1/models`. Для каждой операции сверяйте `availability.operations[].enabled` и `api_path`. [Справочник каталога](https://docs.kvantora.ai/models.md)
2. Храните ключ на сервере или в хранилище секретов. Передавайте его в `Authorization: Bearer …` по HTTPS. Выдавайте права чтения и выбранной операции. [Аутентификация](https://docs.kvantora.ai/authentication.md)
3. Убедитесь, что параметры вашего запроса поддерживаются выбранным endpoint. [Матрица совместимости](https://docs.kvantora.ai/compatibility.md) · [OpenAPI](https://docs.kvantora.ai/openapi.yaml)
4. Оцените текстовый запрос через `POST /v1/chat/quote`. Платный вызов требует авторизации пользователя и стабильного `Idempotency-Key` на логический запрос. [Расходы](https://docs.kvantora.ai/billing.md)
5. При сетевой ошибке проверьте историю или повторите тот же endpoint с тем же телом, API-ключом и `Idempotency-Key` по инструкции. HTTP 202 означает, что итоговый результат ещё не подтверждён. [Ошибки и повторы](https://docs.kvantora.ai/errors.md)

Для автоматизации в визуальном редакторе используйте документацию [Kvantora Flow](https://github.com/Kvantora-ai/kvantora-flow).
