# M001: 

## Vision
Построить фундамент XStorage: модель данных для всех типов активов, AI-pipeline для автоклассификации и группировки, версионирование документов, chat-интерфейс с семантическим поиском, и базовый веб-UI.

## Slice Overview
| ID | Slice | Risk | Depends | Done | After this |
|----|-------|------|---------|------|------------|
| S01 | Data Model & Storage | medium | — | ⬜ | Создаю актив любого типа через API, он сохраняется в облаке шифрованно |
| S02 | AI Classification Pipeline | high | S01 | ⬜ | Загружаю PDF/фото/скрин → система определяет тип, компанию, criticality |
| S03 | Document Versioning | low | S01 | ⬜ | Загружаю новый договор → старый уходит в архив, новый на его место |
| S04 | Chat Interface & Semantic Search | medium | S01, S02 | ⬜ | Пишу 'найди договор аренды' → получаю результаты |
| S05 | Web UI Foundation | medium | S01, S02, S03, S04 | ⬜ | Веб-интерфейс: чат + dashboard с последними активами |
| S06 | Auth & Multi-user | medium | S01 | ⬜ | Регистрация, логин, приглашение партнёра |
