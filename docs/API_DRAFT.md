# MOROKA HQ — API (черновик)

Backend пока отсутствует. Маршруты ниже являются предложением, а не действующим API.

- `GET /health` — состояние координатора.
- `GET /api/projects` — список проектов.
- `POST /api/tasks` — создать задачу.
- `GET /api/tasks/:id` — получить задачу и статус.
- `POST /api/tasks/:id/run` — запустить согласованный workflow.
- `POST /api/tasks/:id/cancel` — отменить задачу.
- `GET /api/tasks/:id/events` — журнал событий и результаты участников.

Все маршруты должны требовать аутентификацию. Формат ошибки: `{ "error": { "code": "CODE", "message": "Human-readable message" } }`.
