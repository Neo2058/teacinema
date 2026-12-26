# TeaCinema — Платформа онлайн-бронирования билетов в кино

> **English Summary:** Full-stack cinema ticketing platform built on a **11-microservice architecture (NestJS + Go, gRPC, RabbitMQ, PostgreSQL, OpenTelemetry)** with a modern **Next.js 15 + TypeScript + Tailwind CSS** web client featuring movie catalog, theater schedules, and an interactive cinema hall seat picker.

Полноценный веб-сервис продажи билетов в кино на микросервисной архитектуре: витрина фильмов, расписание по кинотеатрам и датам, интерактивная схема зала с выбором мест и платёжный поток.

![Next.js](https://img.shields.io/badge/Next.js-15-000000?logo=nextdotjs)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript)
![NestJS](https://img.shields.io/badge/NestJS-Microservices-E0234E?logo=nestjs)
![Go](https://img.shields.io/badge/Go-Media_Service-00ADD8?logo=go)
![TailwindCSS](https://img.shields.io/badge/Tailwind_CSS-4-06B6D4?logo=tailwindcss)
![gRPC](https://img.shields.io/badge/gRPC-Contracts-244C5A)

## Демо и скриншоты

![TeaCinema Demo](docs/screenshots/demo.gif)

| Главная страница | Интерактивный выбор мест |
| :---: | :---: |
| ![Главная](docs/screenshots/desktop-home.png) | ![Выбор мест](docs/screenshots/desktop-seats.png) |

| Расписание сеансов | Страница фильма |
| :---: | :---: |
| ![Расписание](docs/screenshots/desktop-schedule.png) | ![Фильм](docs/screenshots/desktop-movie.png) |

| Кинотеатры | Мобильная версия |
| :---: | :---: |
| ![Кинотеатры](docs/screenshots/desktop-theaters.png) | ![Мобильная](docs/screenshots/mobile-home.png) |

## Ключевые возможности
- Каталог фильмов с баннерами, жанрами, возрастными рейтингами и карточками премьер.
- Расписание сеансов по датам и кинотеатрам с горизонтальным слайдером.
- Интерактивная схема зала: свободные, занятые и выбранные места, расчёт итоговой стоимости, поддержка разных типов мест (кресла / диваны).
- Личный кабинет, авторизация (OTP / Telegram), билеты с QR-кодами и интеграция платёжных методов.
- Сгенерированный типизированный API-клиент (Orval + OpenAPI + TanStack Query).

## Архитектура

```mermaid
flowchart LR
  Client[Next.js 15 Frontend] -->|REST / OpenAPI| GW[API Gateway · NestJS]
  GW -->|gRPC| Auth[auth-service]
  GW -->|gRPC| Users[users-service]
  GW -->|gRPC| Movie[movie-service]
  GW -->|gRPC| Theater[theater-service]
  GW -->|gRPC| Screening[screening-service]
  GW -->|gRPC| Booking[booking-service]
  GW -->|gRPC| Payment[payment-service]
  GW -->|HTTP| Media[media-service · Go]
  Booking -->|Events| MQ[(RabbitMQ)]
  Payment -->|Events| MQ
  MQ --> Notify[notification-service]
  MQ --> Bot[bot-service]
```

## Локальный запуск (фронтенд)

```bash
cd frontend
npm install

# Создайте .env.local с адресами API Gateway и медиа-сервера
cat > .env.local << 'EOF'
NEXT_PUBLIC_API_URL=http://localhost:4000
NEXT_PUBLIC_MEDIA_URL=http://localhost:4200
EOF

npm run dev
```

> Для полного стека микросервисов используйте конфигурации в каталоге `backend/docker/`. Фронтенду нужен запущенный бэкенд (API Gateway и медиа-сервер) по адресам из `.env.local`.

## Статус
Активный флагманский проект портфолио.
