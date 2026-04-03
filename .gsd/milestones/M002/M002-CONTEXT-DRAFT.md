---
depends_on: [M001]
---

# M002: Access Graph & Sharing

## Vision

Построить граф доступов и систему шеринга: кто к чему имеет доступ, шеринг с контролем (TTL, views, email-верификация), аудит использования, автоотзыв при увольнении.

## Provisional Scope

- S01: Access Graph Model — граф-модель доступов, ролевая модель (owner + partners), визуализация
- S02: Sharing Engine — шеринг по ссылке с TTL/views, email-верификация, специализированные UI-экраны
- S03: Audit & Offboarding — usage tracking, аудит доступов, автоотзыв + чеклист при увольнении

## Key Requirements

R007, R008, R009, R011, R012, R014, R015, R020

## Open Questions

- Визуализация графа: готовая библиотека (D3/Cytoscape) или кастомная?
- Формат чеклиста при увольнении: фиксированный или AI-генерированный?
- Email-верификация: свой SMTP или сервис (Resend, SendGrid)?

## Status

CONTEXT-DRAFT — needs dedicated discussion before planning.
