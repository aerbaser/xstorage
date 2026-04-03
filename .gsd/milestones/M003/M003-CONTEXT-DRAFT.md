---
depends_on: [M001, M002]
---

# M003: Telegram Bot

## Vision

Telegram-бот с двумя ролями: (1) quick access для владельца — найти файл, получить пароль, загрузить документ; (2) канал доставки шеринга — получатель стартует бота и видит свои доступы.

## Provisional Scope

- S01: Bot Core — Quick Access — поиск, получение файлов/паролей через бота
- S02: Bot Sharing Channel — шеринг через TG, получатель стартует бота, видит доступы

## Key Requirements

R010, R016

## Open Questions

- Авторизация в боте: по номеру телефона, по коду с веб-интерфейса, или привязка аккаунта?
- Как отображать пароли в TG безопасно? (self-destructing messages?)

## Status

CONTEXT-DRAFT — needs dedicated discussion before planning.
