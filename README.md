# Kvantora API — единый API для нейросетей

Квантора (Kvantora.ai) — агрегатор нейросетей с OpenAI-совместимым API и оплатой в рублях. **400+ моделей**. Доступные операции и цены указаны в актуальном каталоге. В одном API можно подключить GPT, Claude, Gemini, DeepSeek и модели для работы с изображениями, видео и звуком.

[Каталог моделей](https://kvantora.ai/models) · [Кабинет](https://app.kvantora.ai/) · [Быстрый старт](https://docs.kvantora.ai/quickstart) · [OpenAPI](https://docs.kvantora.ai/openapi.yaml)

## Быстрый старт

1. Создайте API-ключ в кабинете и задайте его на сервере как `KVANTORA_API_KEY`.
2. Выберите публичный ID модели из каталога. Для чтения через API выдайте ключу право `models:read`.
3. Укажите `https://api.kvantora.ai/v1` как базовый URL OpenAI-совместимого клиента. Поддерживаемые параметры проверьте по [матрице совместимости](https://docs.kvantora.ai/compatibility).

```bash
curl --fail-with-body --silent --show-error \
  'https://api.kvantora.ai/v1/models?operation=chat&enabled=true&page_size=20' \
  -H "Authorization: Bearer ${KVANTORA_API_KEY}"
```

Этот запрос читает каталог. Скопируйте поле `id` и проверьте `availability.operations[].enabled` для нужной операции. [Справочник каталога](https://docs.kvantora.ai/models)

## Первый текстовый запрос

Перед отправкой оцените то же тело через `POST /v1/chat/quote`. Оценка показывает предварительную стоимость без запуска модели. [Быстрый старт с оценкой](https://docs.kvantora.ai/quickstart)

Сохраните пример как `request.mjs`. Задайте `KVANTORA_MODEL_ID` из каталога и уникальный `KVANTORA_REQUEST_ID` для этого запроса. Запуск `node request.mjs` вызывает модель и может привести к списанию.

```js
const { KVANTORA_API_KEY, KVANTORA_MODEL_ID, KVANTORA_REQUEST_ID } = process.env;
if (!KVANTORA_API_KEY || !KVANTORA_MODEL_ID || !KVANTORA_REQUEST_ID) {
  throw new Error('Задайте ключ, публичный ID модели и ID запроса в окружении');
}

const response = await fetch('https://api.kvantora.ai/v1/chat/completions', {
  method: 'POST',
  redirect: 'error',
  headers: {
    Authorization: `Bearer ${KVANTORA_API_KEY}`,
    'Content-Type': 'application/json',
    'Idempotency-Key': KVANTORA_REQUEST_ID,
  },
  body: JSON.stringify({
    model: KVANTORA_MODEL_ID,
    messages: [{ role: 'user', content: 'Объясни, что такое эмбеддинг, в двух фразах.' }],
    max_tokens: 200,
  }),
});
const result = await response.json();
if (response.status === 202) {
  console.log('Запрос ещё обрабатывается:', result.id);
} else if (!response.ok) {
  console.error(response.status, result.error?.code);
  process.exitCode = 1;
} else {
  console.log(result.choices?.[0]?.message?.content);
}
```

Если соединение оборвалось, сохраните тело, ключ доступа, endpoint и `Idempotency-Key` исходного запроса. По ним можно сверить результат, не создавая новый платный вызов. [Ошибки и безопасные повторы](https://docs.kvantora.ai/errors)

## Для ИИ-агентов

- [Справочник по всем операциям API](https://github.com/Kvantora-ai/docs/tree/main/api-reference) — отдельная страница с параметрами, ответами и примерами для каждого метода.
- [llms.txt](./llms.txt) — индекс руководств и машиночитаемых материалов.
- [AGENTS.md](./AGENTS.md) — контекст для выбора модели и настройки клиента.
- [SKILL.md](./SKILL.md) — как подобрать модель и подключить OpenAI-совместимый клиент.
- [MCP](https://docs.kvantora.ai/mcp) — подключение совместимых клиентов.

Сценарии, интеграции и ИИ-агенты описаны в [Kvantora Flow](https://github.com/Kvantora-ai/kvantora-flow).

Поддержка — [support@kvantora.ai](mailto:support@kvantora.ai).
