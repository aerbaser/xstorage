# XStorage

AI-first система управления бизнес-активами: документы, пароли, банковские карты, подписки, счета. Единое хранилище с графом доступов, умной классификацией и мультиканальным шерингом.

## Current State

Project initialized. Discussion complete, requirements captured, milestone sequence confirmed.

## Stack

- **Frontend/Backend:** Next.js (full-stack)
- **AI:** LLM через CLI-подписки (Claude CLI / Codex CLI), pluggable provider abstraction
- **Storage:** Cloud (encrypted), file storage for documents
- **Database:** TBD (likely PostgreSQL + vector store for semantic search)
- **Platform:** Web application + Telegram bot
- **Auth:** TBD

## Milestone Sequence

1. **M001: Core Platform** — Data model, AI classification, chat interface, web UI, auth
2. **M002: Access Graph & Sharing** — Граф доступов, шеринг с верификацией, аудит, offboarding
3. **M003: Telegram Bot** — Quick access бот + sharing channel через Telegram
4. **M004: SaaS Foundation** — Multi-tenant, billing, onboarding

## Key Decisions

- Chat-first UI with specialized screens for specific flows (sharing, audit, offboarding)
- AI is core, not decorative: classifies, groups, scores criticality, searches
- LLM via CLI subscriptions (not API) — pluggable provider for future migration
- Architecture SaaS-ready from day one, but launching for personal use first
- Sharing: public links with TTL/view count + email verification + Telegram bot delivery
- Offboarding: auto-revoke all access + generated checklist of what to change externally
