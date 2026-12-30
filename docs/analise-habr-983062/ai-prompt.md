---
* Базовый контекст для AI
Результат сохраняй в [ai-answer.md](ai-answer.md).
Ответ на русском языке.
Экономь токены. Отвечай по сути.
---

Прочел статью https://habr.com/ru/articles/983062/ и ознакомился с кодом в репозитарии https://github.com/comerc/round-squares/tree/2FA

Вопросы:
1. Почему в https://github.com/comerc/round-squares/blob/2FA/AGENTS.md ссылка на https://github.com/comerc/round-squares/blob/2FA/openspec/AGENTS.md ?
2. Является ли оправданным создание /openspec/AGENTS.md ?


-- Вопрос 2026-12-30_15-00

> Корневой AGENTS.md — это не самостоятельный документ, а управляемый блок, который генерирует openspec init (между маркерами <!-- OPENSPEC:START --> и <!-- OPENSPEC:END -->).

Почему в моем проекте нет AGENTS.md после `openspec init`?

-- Вопрос 2026-12-30_18-20

Ты писал, что создание `/openspec/AGENTS.md` оправдано.

Почему в таком случае разработчики openspec отказались от этого подхода в версии 2.* ?
