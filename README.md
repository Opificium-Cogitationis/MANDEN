# Мандэн \[万伝\] \[マンデン\]

Проект: аналог Shikimori (аниме/манга каталог + социальная платформа)

Frontend:
- Nuxt 4 — фронтенд (SSR/SPA)

Backend:
- Rust (Axum) — основной backend API
- GraphQL — API слой (единая точка доступа)

Database layer:
- PostgreSQL — основная база данных
- Redis — кэширование, сессии, rate limiting

Search:
- Meilisearch ИЛИ OpenSearch — полнотекстовый поиск и индексация

Storage:
- MinIO — объектное хранилище (аватары, постеры, изображения)

Background processing:
- RabbitMQ — очередь задач (надёжная обработка)
  - пересчёт рейтингов
  - генерация рекомендаций
  - импорт данных (AniList/MAL)
  - email-рассылки и уведомления
  - тяжёлые асинхронные задачи

Real-time layer:
- WebSockets — доставка событий в UI (реалтайм)
- (опционально) NATS — event bus для лёгких событий системы:
  - лайк поставлен
  - комментарий добавлен
  - подписки / social activity
  - обновление activity feed
  - события для WebSocket gateway

Infrastructure:
- Docker — контейнеризация всех сервисов
- NGINX — reverse proxy + TLS + балансировка

Архитектурные принципы:
- RabbitMQ используется только для гарантированных задач (jobs)
- NATS используется только для быстрых событий (event-driven UX)
- WebSockets используют события из backend (возможно через NATS)
- PostgreSQL — source of truth для всех данных


```
                 ┌────────────┐
                 │   Nuxt 4   │
                 │ (Frontend) │
                 └─────┬──────┘
                       │
                 GraphQL API
                       │
            ┌──────────▼──────────┐
            │   Rust Backend      │
            │      (Axum)         │
            └───┬─────┬─────┬────┘
                │     │     │     │
                │     │     │     │
          PostgreSQL Redis Search WebSockets Gateway
                │        │        │
                │        │        │
                │        │   Real-time events
                │        │        │
                │        └────────▼────────┐
                │                 NATS      │ (optional event bus)
                │          (light events)   │
                │                            │
                └────────────┬──────────────┘
                             │
                       RabbitMQ (Queue)
                     (background jobs)
                             │
          ┌──────────────────┼──────────────────┐
          │                  │                  │
   rating/recalc     recommendations     imports/notifications

                             │
                      Object Storage
                             │
                           MinIO

Infrastructure layer:
- Docker (все сервисы)
- NGINX (reverse proxy + TLS + routing)
```             
