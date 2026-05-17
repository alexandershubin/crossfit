---
title: CrossFit Coach Platform — Design Spec
date: 2026-05-17
status: draft (awaiting user review)
language_of_doc: Russian
author: brainstorming session — alexandershubin + Claude (Opus 4.7)
---

# CrossFit Coach Platform — Design Spec

## 0. Краткое резюме

**Продукт:** SaaS-платформа для коучей functional fitness / CrossFit (как affiliated, так и не affiliated) для русскоязычного и CEE-рынка. Закрывает связку: создание программ → доставка тренировок индивидуальным атлетам и группам → логирование результатов атлетами → видео-разбор техники.

**Аудитория:** Online + in-box коучи functional fitness (CrossFit-only, CrossFit+Hyrox hybrid, hybrid strength/conditioning), ведущие индивидуальных клиентов или малые группы (до 10 атлетов в группе).

**Стек:** Next.js (coach web) + Expo React Native (athlete mobile) + NestJS + PostgreSQL + Prisma + Stripe + Cloudflare Stream, в монорепо через Turborepo.

**Цена:** $10/мес flat в MVP для CEE-рынка, $20/мес PRO tier с AI form review в Phase 2.

**Цель:** $1000 годовой чистой прибыли за 12 месяцев (~12-15 платящих коучей усреднённо за год).

**Сроки:** Phase 0 (foundation + валидация) — 2-3 недели; Phase 1 (MVP) — 10-12 недель.

**Differentiator (8 осей):** CrossFit-native programming methodology (типы AMRAP/EMOM/For Time/Strength/Hyrox-race + Rx/Scaled tiers) + Hyrox support + AI form review (Phase 2) + RU/EN/SR multi-language + modern UX + mobile-first атлет (Expo RN) + transparent flat pricing + Open prep workflow. **Сильнейшие оси:** CrossFit-native + AI + multilingual.

**Competitor stance:** Главный прямой конкурент — TRNR (trnr.ru, ~1000₽/мес), generic exercise constructor с video library. Близкие: Simple Fit, InSkill, Trainero. Наш target — коучи на Excel/WhatsApp (не отбор у TRNR-клиентов) + niche CrossFit/Hyrox-specific gap, не закрытый TRNR.

---

## 1. Vision & Personas

### Primary: Coach (платящий пользователь)

- **Возраст/опыт:** 25-45 лет, L1/L2 сертифицирован (или эквивалент)
- **Объём практики:** 5-50 активных клиентов
- **Архетипы:** online solo-коуч (CrossFit или CrossFit+Hyrox), in-box коуч с 1-on-1 клиентами, online group programmer, hybrid functional fitness coach
- **Сейчас использует:** Google Sheets / Excel для программ, WhatsApp/Telegram для доставки и видео, Notion/Drive для заметок
- **Главные боли:**
  - 1-2 часа в неделю на клиента уходит на admin
  - Нет централизованных данных — где результат прошлой недели?
  - Видео-разбор в WhatsApp = хаос (теряются, нет очереди, нет привязки к движению)
  - Невозможно переиспользовать программы между клиентами без копипасты
- **Willingness to pay (CEE):** $10/мес базовый, $20 за PRO

### Secondary: Athlete (пользователь, не платит в MVP)

- **Возраст:** 20-50 лет, тренируется 3-6 раз/неделю
- **Контекст:** есть коуч (1-on-1) или подписан на групповой трек
- **Главные боли:** нет единого места «сегодняшняя тренировка + логирование», видео формы в WhatsApp неловко
- **Не платит, но критичен:** если атлет не пользуется → коуч не видит данных → коуч отписывается. Engagement атлета = retention коуча.

### Tertiary (v4 only, designed for, not built): Box Owner

- Владелец одного бокса (50-200 членов, 2-5 коучей)
- Сейчас использует: Wodify/PushPress + WhatsApp + Excel
- Boli: коучи используют разрозненные личные тулзы; нет единой программы для бокса без full PMS
- Willingness to pay: $100-200/мес за box-level features (Phase 4)

### Value Propositions

| Кому | Предложение | Тариф |
|---|---|---|
| Coach | «Замени Excel + WhatsApp одним инструментом» | $10/мес Basic, $20 PRO (с AI) |
| Athlete | «Видишь сегодняшнюю тренировку, логируешь за 10 секунд, отправляешь видео коучу» | Free (через подписку коуча) |
| Box Owner (v4) | «Все коучи бокса в одной системе» | $150-200/мес |

### Key Metrics

- **North Star:** платящие коучи (MRR)
- **Health metrics:** активных атлетов на коуча, % залогированных назначенных тренировок, видео-загрузок в неделю
- **Churn proxy:** недели подряд без активности коуча

### Локализация и рынки

- **Phase 0 / MVP:** Russian + English UI
- **Phase 1.5:** Serbian
- **Маркетинг приоритет:** Russian-speaking online коучи (Россия + диаспора + СНГ + Сербия) → Serbian local → English international

### Конкурентный ландшафт и наша позиция

**Прямой конкурент (RU):** TRNR (trnr.ru) — ~1000₽/мес ($11), generic exercise constructor с video library 500+, iOS/Android для клиентов, video upload, leaderboards. Established product.

**Близкие конкуренты (RU):** Simple Fit (без групп), InSkill (+питание +платежи), Trainero (Finnish с RU, AI workout builder), FitConnect.

**Косвенные (CRM/club management):** FitBase, 1С:Фитнес клуб, impulseCRM, Rubitime.

**Балканский рынок:** Treniraj Lako (generic Balkan-localized), FitKofer (service-orientированный), Muscle Mind, MyFitWorld. CrossFit/Hyrox-специализированного нет.

**Hyrox в RU/Serbian:** **Gap** — FITR (официальный coaching partner Hyrox) только English. Никто из RU/Serbian игроков не закрыл.

#### 8 differentiation axes vs TRNR

| Ось | TRNR | Мы | Сила |
|---|---|---|---|
| 1. CrossFit-native programming (типы AMRAP/EMOM/For Time/Strength + Rx/Scaled tiers + CrossFit movements) | Generic constructor | First-class types и UI | 🔥 Strong |
| 2. Hyrox support | Нет | Race templates + Hyrox-mode | 🟡 Supporting |
| 3. AI form review (Phase 2) | Нет | MediaPipe + LLM разметка | 🔥 Strong |
| 4. UX/Design | Dated B2B SaaS look | Modern shadcn/Tailwind + impeccable review | 🟡 Supporting |
| 5. Mobile-first атлет | iOS/Android есть, качество variable | Expo RN native с day 1 | 🟡 Supporting |
| 6. Multi-language | Только RU | RU + EN + SR | 🔥 Strong |
| 7. Transparent pricing | Tier по числу клиентов | Flat $10 + $20 PRO | 🟡 Supporting |
| 8. Open prep workflow | Нет | Шаблоны под Open анонсы | 🟡 Supporting |

**Стратегия:** target audience — НЕ отбор у TRNR-клиентов (switching cost высокий), а **«ещё-не-на-SaaS» сегмент** (коучи на Excel + WhatsApp) + niche CrossFit/Hyrox-specific gap.

---

## 2. User Flows (high-level)

### Coach (primary) end-to-end happy path

```
1. Sign up → выбирает язык (RU/EN) → email + password
2. Onboarding: имя, фото, специализация, # клиентов, подключить Stripe (или skip → 7-day trial)
3. Создать первого клиента: email-invite или magic-link
4. Создать первый workout / программу:
   - Из шаблона (готовые CrossFit-style WOD: AMRAP, EMOM, For Time, Strength)
   - Или с нуля: movements → reps/sets/weight/duration
5. Назначить программу/workout:
   - Конкретному атлету (1-on-1)
   - Группе атлетов (online трек / box-class)
   - С датой (сегодня / завтра / расписание на неделю)
6. Получает пуш/email когда атлет залогировал результат
7. Открывает дашборд атлета: история, PRs, видео в очереди
8. Открывает видео-разбор: видит видео + контекст. Отвечает текстом / voice / video
9. Получает недельный digest (cron): кто залогировал/пропустил, PR-ы, кому написать
10. Управляет подпиской через Stripe Portal
```

### Athlete (secondary) end-to-end happy path

```
1. Получает invite от коуча (email или ссылка)
2. Регистрируется → выбирает app (mobile RN или web)
3. Видит "Today's workout": структурированно, scaling options
4. Делает тренировку → логирует результат за 30 секунд
5. Если не залогировал к вечеру — cron-нудж (push)
6. Решает снять видео формы → кнопка "Send video to coach":
   - Запись/выбор → автопривязка к workout → background upload
7. Получает уведомление: "Coach ответил на твоё видео"
8. Личная секция: история, графики PR, streak
```

### Box Owner (v4) — только эскиз

```
1. Sign up как Owner → создаёт Organization (бокс)
2. Приглашает coaches под свой бокс
3. Видит aggregate-дашборд: активность всех коучей, retention клиентов
4. Платит за box-level подписку
5. Может задавать "house programming"
```

### Ключевые принципы flows

1. **Группа атлетов — first-class сущность**, не hack
2. **Athlete onboarding через invite от коуча**, не self-signup (снимает CAC, привязывает к продукту через коуча)
3. **Видео — часть workout-flow**, не отдельный модуль
4. **Cron-нуджи дают retention** атлету → retention коуча
5. **Stripe Portal для self-service** биллинга
6. **Trial 7 дней без карты** в onboarding

### Что НЕ в MVP-flows (намеренно)

- ❌ Chat коуч-атлет — оставляем WhatsApp/Telegram
- ❌ Сложные intake-формы для нового клиента (PAR-Q, цели) — v2
- ❌ Сложные periodization-helpers — v2
- ❌ Nutrition tracking — никогда (или v∞)
- ❌ AI form review — Phase 2
- ❌ Marketplace платежи athlete→coach — Phase 3+ (см. § 5)
- ❌ Box admin / multi-coach org — Phase 4

---

## 3. Data Model

### Cluster 1: Identity & Multi-tenancy

```mermaid
erDiagram
    Organization ||--o{ Membership : has
    User ||--o{ Membership : has
    User ||--o| Coach : "is a"
    User ||--o| Athlete : "is a"
    Coach ||--o{ CoachAthleteRelationship : coaches
    Athlete ||--o{ CoachAthleteRelationship : "coached by"

    Organization {
        uuid id PK
        string name
        enum type "solo_coach|online_business|box"
        uuid current_subscription_id FK
        jsonb settings
        timestamp created_at
    }
    User {
        uuid id PK
        string email UK
        string password_hash
        string first_name
        string last_name
        string photo_url
        enum language "ru|en|sr"
        string timezone
        timestamp email_verified_at
        timestamp created_at
    }
    Membership {
        uuid id PK
        uuid user_id FK
        uuid organization_id FK
        enum role "owner|head_coach|coach|athlete|front_desk"
        enum status "active|invited|inactive"
    }
    Coach {
        uuid user_id PK_FK
        text bio
        enum specialization "functional|crossfit|strength|hybrid"
        string certification_level
        string stripe_connect_account_id "nullable - foundation for v3"
        enum default_currency "USD|EUR|RUB|RSD"
    }
    Athlete {
        uuid user_id PK_FK
        decimal height_cm
        decimal weight_kg
        jsonb benchmark_prs "denormalized"
        text private_notes "видны только коучу"
    }
    CoachAthleteRelationship {
        uuid id PK
        uuid coach_id FK
        uuid athlete_id FK
        enum status "active|paused|ended"
        timestamp started_at
        timestamp ended_at
    }
```

**Ключевые решения:**
- Multi-tenant через `Organization` (solo_coach = orgsize 1; box = orgsize many) — позволяет добавить Phase 4 без переписывания
- `Membership` с расширяемым `role` enum
- `User` + extension tables (`Coach`, `Athlete`) — table inheritance
- `CoachAthleteRelationship` — отдельная сущность, поддерживает смену коуча, нескольких коучей у атлета
- `language` на `User` — i18n из коробки
- `stripe_connect_account_id nullable` — foundation для v3 marketplace

### Cluster 2: Programming

```mermaid
erDiagram
    Movement ||--o{ WorkoutMovement : "used in"
    Workout ||--o{ WorkoutMovement : contains
    Workout ||--o{ ProgramWorkout : "scheduled in"
    Program ||--o{ ProgramWorkout : contains
    Coach ||--o{ Workout : creates
    Coach ||--o{ Program : creates

    Movement {
        uuid id PK
        jsonb name_i18n "name по языкам"
        enum category "oly|gymnastics|metcon|strength|accessory"
        bool has_weight
        bool has_reps
        bool has_time
        bool has_distance
        string demo_video_url
        jsonb description_i18n
    }
    Workout {
        uuid id PK
        uuid coach_id FK
        uuid organization_id FK
        string name
        enum format "crossfit|hyrox|strength|custom"
        enum type "strength|amrap|emom|for_time|tabata|hyrox_race|custom"
        text description
        jsonb structure "rounds, time_cap, rest_intervals, hyrox_stations"
        bool is_template
        uuid parent_template_id FK
        timestamp created_at
    }
    WorkoutMovement {
        uuid id PK
        uuid workout_id FK
        uuid movement_id FK
        int order_index
        int prescribed_reps
        int prescribed_weight_grams "integer minor units"
        int prescribed_time_seconds
        int prescribed_distance_meters
        jsonb scaling_options
        text notes
    }
    Program {
        uuid id PK
        uuid coach_id FK
        uuid organization_id FK
        string name
        int duration_weeks
        text description
    }
    ProgramWorkout {
        uuid program_id FK
        uuid workout_id FK
        int day_offset
    }
```

**Ключевые решения:**
- `Movement` как библиотека с локализацией (seed 50-80 CrossFit-движений)
- Все числа в **minor units** (`grams`, `seconds`, `meters`) — никаких float
- `Workout.is_template` для переиспользования

### Cluster 3: Activity & Logging

```mermaid
erDiagram
    Workout ||--o{ Assignment : "scheduled as"
    Athlete ||--o{ Result : logs
    Workout ||--o{ Result : "result of"
    Assignment ||--o| Result : "produces"
    Result ||--o{ VideoSubmission : "may have"
    VideoSubmission ||--o| VideoAnalysis : "AI-analyzed (v1.1)"
    VideoSubmission ||--o| CoachReview : "reviewed via"
    Group ||--o{ GroupMember : has
    Group ||--o{ Assignment : "can be assigned to (polymorphic via assigned_to_id)"

    Assignment {
        uuid id PK
        uuid workout_id FK
        enum assigned_to_type "athlete|group"
        uuid assigned_to_id
        date scheduled_for
        uuid assigned_by_coach_id FK
        enum status "scheduled|completed|missed|skipped"
        text coach_notes
    }
    Result {
        uuid id PK
        uuid assignment_id FK "nullable - drop-in logging"
        uuid athlete_id FK
        uuid workout_id FK
        timestamp logged_at
        jsonb performance
        int perceived_exertion "1-10"
        enum scaling_used "rx|scaled|beginner|custom"
        text notes
    }
    VideoSubmission {
        uuid id PK
        uuid athlete_id FK
        uuid result_id FK "nullable"
        uuid workout_id FK
        uuid movement_id FK
        string storage_url "Cloudflare Stream"
        string thumbnail_url
        int duration_seconds
        enum status "uploading|ready|reviewed"
        timestamp uploaded_at
        timestamp reviewed_at
    }
    VideoAnalysis {
        uuid video_id PK_FK
        enum status "pending|analyzed|failed"
        string pose_keypoints_url
        jsonb flagged_moments "[{timestamp, issue, severity}]"
        string model_version
        timestamp generated_at
    }
    CoachReview {
        uuid id PK
        uuid video_id FK
        uuid coach_id FK
        text text_response
        string voice_response_url
        string video_response_url
        jsonb timestamped_comments
        timestamp responded_at
    }
    Group {
        uuid id PK
        uuid coach_id FK
        uuid organization_id FK
        string name
    }
    GroupMember {
        uuid group_id FK
        uuid athlete_id FK
        timestamp joined_at
    }
```

**Ключевые решения:**
- `Assignment.assigned_to_type + assigned_to_id` — polymorphic для individual/group
- `Result.assignment_id nullable` — drop-in logging возможен
- `VideoAnalysis` отдельная таблица, **foundation для Phase 2 AI** (создаётся в MVP пустой)
- `VideoSubmission.movement_id` — критично для AI form review позже
- `CoachReview.timestamped_comments` JSON

### Cluster 4: Billing

```mermaid
erDiagram
    Organization ||--o{ Subscription : has
    Plan ||--o{ Subscription : "subscribed to"

    Plan {
        uuid id PK
        string name "Basic|Pro|Enterprise"
        jsonb price_by_currency "{USD:1000, RUB:90000, RSD:110000}"
        enum billing_period "monthly|yearly"
        jsonb features "{max_athletes, has_ai_review, has_marketplace}"
        bool active
    }
    Subscription {
        uuid id PK
        uuid organization_id FK
        uuid plan_id FK
        string stripe_subscription_id
        string stripe_customer_id
        enum status "trialing|active|past_due|canceled|unpaid"
        enum currency "USD|EUR|RUB|RSD"
        int amount_minor_units
        timestamp current_period_start
        timestamp current_period_end
        timestamp trial_end
        timestamp canceled_at
    }
```

**Ключевые решения:**
- `price_by_currency` JSON в `Plan` — один Plan, разные валюты
- `amount_minor_units` integer — никаких float для денег
- `features` JSON — feature flags как часть тарифа
- `stripe_customer_id` отдельно от `stripe_subscription_id`

### Cluster 5: Support

```mermaid
erDiagram
    User ||--o{ Notification : receives
    User ||--o{ ScheduledTask : "target of"

    Notification {
        uuid id PK
        uuid user_id FK
        enum type "video_ready|result_logged|reminder|weekly_digest"
        string title
        text body
        jsonb data "deep-link payload"
        timestamp read_at
        timestamp created_at
    }
    ScheduledTask {
        uuid id PK
        enum type "daily_log_reminder|weekly_digest|reactivation"
        uuid target_user_id FK
        timestamp scheduled_for
        timestamp last_run_at
        enum status "pending|running|completed|failed"
        jsonb context
    }
    AuditLog {
        uuid id PK
        uuid actor_user_id FK
        string action
        string entity_type
        uuid entity_id
        jsonb changes
        timestamp created_at
    }
```

### Поддержка будущих фич с MVP day 1

| Feature | Готовность data model |
|---|---|
| MVP: programming, delivery, logging | ✅ Полностью |
| MVP: video upload + manual review | ✅ Полностью |
| MVP: i18n (RU/EN) | ✅ User.language + Movement._i18n |
| MVP: subscription billing | ✅ Subscription + Plan + multi-currency |
| MVP: cron reminders | ✅ ScheduledTask |
| Phase 2: AI form review | ✅ VideoAnalysis таблица готова |
| Phase 1.5: Сербский язык | ✅ Просто новый ключ в _i18n полях |
| Phase 3: per-athlete pricing | ✅ Plan.features JSON позволяет |
| Phase 3+: marketplace платежи | ✅ Coach.stripe_connect_account_id готов |
| Phase 4: box owners | ✅ Organization.type=box + Membership.role |

---

## 4. Architecture & Integrations

### Общая картина

```mermaid
graph TB
    subgraph "Clients"
        WebCoach["Next.js App (Coach Web)"]
        MobileAthlete["Expo RN (Athlete Mobile)"]
        WebAthlete["Next.js (Athlete fallback)"]
    end
    subgraph "Backend"
        API["NestJS API"]
        Cron["NestJS Scheduler"]
        Worker["Background Worker (Phase 2: AI)"]
    end
    subgraph "Data"
        PG[("PostgreSQL via Prisma")]
        Redis[("Redis (optional MVP)")]
    end
    subgraph "External"
        Stripe
        CFStream["Cloudflare Stream"]
        Resend
        ExpoPush["Expo Push"]
        Sentry
    end
    WebCoach --> API
    MobileAthlete --> API
    API --> PG
    API --> Stripe
    API --> CFStream
    API --> Resend
    API --> ExpoPush
    Cron --> API
    Stripe -.webhook.-> API
    CFStream -.webhook.-> API
```

### Repo Structure (Turborepo monorepo)

```
crossfit/
├── apps/
│   ├── web/          # Next.js (coach web + athlete fallback)
│   ├── mobile/       # Expo RN (athlete mobile)
│   └── api/          # NestJS backend
├── packages/
│   ├── shared/       # TS types, zod schemas (общие)
│   ├── i18n/         # Translations (ru, en, sr)
│   ├── ui-web/       # Reusable React components
│   ├── ui-mobile/    # Reusable RN components
│   └── eslint-config/
├── docs/
│   └── superpowers/specs/    # This document
├── docker-compose.yml         # Postgres + Redis local
├── turbo.json
└── package.json
```

### NestJS Modules

| Module | Ответственность | Зависит от |
|---|---|---|
| `AuthModule` | Signup, login, JWT, password reset, OAuth (v2) | UsersModule |
| `UsersModule` | User CRUD, profile, language | — |
| `OrgsModule` | Organizations, Memberships, roles | UsersModule |
| `CoachModule` | Coach данные, athlete management | UsersModule, OrgsModule |
| `AthleteModule` | Athlete profile, мои workouts | UsersModule, OrgsModule |
| `LibraryModule` | Movements (seed + custom) | — |
| `ProgrammingModule` | Workouts, Programs, WorkoutMovements | LibraryModule |
| `ActivityModule` | Assignments, Results | ProgrammingModule |
| `GroupModule` | Groups, GroupMembers | AthleteModule |
| `VideoModule` | VideoSubmission, CoachReview, **Cloudflare Stream adapter** | ActivityModule |
| `BillingModule` | Plans, Subscriptions, **PaymentService abstraction** | OrgsModule |
| `NotificationModule` | Notifications, email (Resend), push (Expo) | UsersModule |
| `SchedulerModule` | Cron jobs, ScheduledTask state | NotificationModule |
| `AIModule` (Phase 2) | Video pose-estimation pipeline, LLM feedback | VideoModule |
| `I18nModule` | Translation runtime для backend errors/emails | — |

**Принципы:**
- Module экспортирует только свой Service (не Repository, не utils)
- DTO с zod-схемой на входе/выходе каждого controller
- Никаких raw SQL — через Prisma
- `PaymentService` — интерфейс, реализация `StripePaymentService` через DI (swap-готовность)

### Web (Next.js 14 App Router)

```
apps/web/app/
├── (public)/         # Лендинг, pricing, blog (RU/EN/SR)
├── (auth)/           # Login/signup
├── (coach)/          # Coach dashboard (защищено middleware)
├── (athlete)/        # Athlete web fallback
└── api/              # webhooks (Stripe), auth
```

Stack: **App Router**, Server Actions для простых форм, **next-intl** для i18n, **TanStack Query** для server state, **Zustand** для client state, **Tailwind + shadcn/ui**.

### Mobile (Expo RN)

```
apps/mobile/
├── app/              # Expo Router (file-based)
│   ├── (auth)/
│   └── (tabs)/{today,history,videos,profile}
├── components/
└── api/              # API client (shared types из packages/shared)
```

Stack: **Expo SDK 50+**, **Expo Router**, **EAS Build**, **Cloudflare Stream RN player**, **Expo Push**, **expo-background-upload**.

### External Services

| Сервис | Назначение | Стоимость |
|---|---|---|
| Stripe | SaaS subscription, billing portal | ~2.9% + 30¢ |
| Cloudflare Stream | Видео storage, transcoding, playback | $1/1000 min stored + $1/1000 min delivered |
| Resend | Транзакционные emails | Free до 3k/мес, потом $20/мес |
| Expo Push | Mobile notifications | Free |
| Sentry | Error tracking | Free tier 5k events/мес |
| PostHog | Product analytics | Free tier 1M events/мес |
| Neon Postgres | Database | Free tier + $19/мес pro |
| Railway / Fly.io | Backend hosting | ~$5-20/мес |
| Vercel | Web hosting | Free tier (Pro $20) |
| EAS Build | Mobile builds | Free 30 builds/мес |
| Apple Developer | App Store | $99/год |
| Google Play | One-time | $25 |

**Месячные расходы в начале:** ~$30-50/мес + $99/год Apple.

### Auth Strategy

**MVP:**
- Email + password (bcrypt)
- JWT access token (15 min) + refresh token (30 дней, HTTP-only cookie / SecureStore)
- Email verification (Resend)
- Password reset

**v2:**
- Google Sign-In (особенно для атлетов)
- Apple Sign-In (обязательно для iOS app)

**НЕ используем:** Clerk/Auth0/Supabase Auth — vendor lock-in. NestJS Passport покрывает 95% нужд.

### Deployment

- **Trunk-based:** main всегда deployable
- **Preview deploys на Vercel** для PR
- **PostHog feature flags** для постепенного rollout
- **Tests в CI:** Jest unit + integration с реальной БД (testcontainers)
- **Migrations:** автоматически при deploy backend (`prisma migrate deploy`)

### Local Dev

```bash
docker-compose up -d        # Postgres + Redis
pnpm install
pnpm dev                    # turbo: web + api + mobile параллельно
```

**Цель: 5 минут от git clone до работающего стека.**

### Что НЕ в архитектуре (намеренно)

- ❌ Multi-region deploy
- ❌ Microservices (монолит NestJS — на годы)
- ❌ Kubernetes (Railway/Fly справятся)
- ❌ GraphQL (REST + zod проще)
- ❌ Event sourcing / CQRS

---

## 5. Roadmap & Phases

### Phase 0: Foundation (~2-3 недели)

**Параллельно с валидацией.**

| Задача | DoD |
|---|---|
| Monorepo через Turborepo (apps/web, apps/mobile, apps/api, packages/shared) | `pnpm dev` поднимает всё |
| Docker Compose: Postgres + Redis | `docker-compose up -d` работает |
| NestJS API скелет + healthcheck | `/health` отвечает 200 |
| Prisma + миграции для всех сущностей из §3 | Все таблицы есть в DB |
| AuthModule (signup/login/JWT/refresh) | Можно зарегаться через API |
| i18n setup: RU + EN из day 1 | Базовые строки на 2 языках |
| Next.js скелет + tailwind + shadcn/ui | Landing + login страницы есть |
| Expo RN скелет + Expo Router | App запускается на симуляторе |
| GitHub Actions: lint + test + типы | CI зелёный |
| Vercel + Railway deploy pipelines | Push в main → deploy |
| **CLAUDE.md + .claude/settings.json + 2-3 базовых skills** | Файлы созданы |
| **Excalidraw flows для 8-12 ключевых экранов** | Артефакты в `docs/design/flows/` |
| **5-7 hi-fi прототипов через `frontend-design` скилл, ревью через `impeccable`** | Артефакты в `docs/design/prototypes/` |

**Критерий выхода:** регистрация работает через web и mobile, оба видят одного пользователя, deploy автоматический.

### Параллельно: Валидация (2 недели, твоя работа)

| Задача | Объём |
|---|---|
| Лендинг на Framer/Carrd (RU + EN) | 1 день |
| Публикации в r/CrossFitCoaching, RU-Telegram фитнес-каналах | 5-10 постов |
| Личные визиты в local functional fitness залы | 3-5 визитов |
| DM с RU-speaking online коучами через IG | 15+ контактов |
| Структурированные интервью (30 мин) | 10+ разговоров. Ключевые вопросы: **используешь TRNR? чего там не хватает? нужна ли Hyrox-поддержка? готов платить $10 за CrossFit-специфику и AI form review?** |

**GO criterion:** 3+ коуча говорят «возьму за $10 если будет [X]», 1+ готов начать тест прямо сейчас.
**NO-GO criterion:** меньше 3 готовых платить, или массовая реакция «у меня уже есть/мне хватает» → **возвращаемся к brainstorming до кода.**

### Phase 1: MVP (~10-12 недель, 5 спринтов)

**Sprint 1 (2 нед): Programming Foundation**
- Movement library (80-100 CrossFit + Hyrox-specific movements, локализация на 3 языка)
- Workout CRUD (builder с типами AMRAP/EMOM/For Time/Strength/Hyrox-race)
- Program builder (sequence of workouts)
- 10+ pre-seeded templates: CrossFit benchmarks (Fran, Murph, Cindy) + Hyrox race templates
- Coach web UI: библиотека, создание workout, создание program
- **DoD:** коуч создаёт workout с движениями, prescribed reps/weight, scaling. Собирает program на 4 недели. Hyrox race-mode workouts работают.

**Sprint 2 (2 нед): Athletes, Groups & Assignments**
- Athlete invite flow (email + magic link)
- CoachAthleteRelationship management
- Groups CRUD + GroupMember
- Assignment (workout → athlete/group, с датой)
- Coach web UI: «мои атлеты», «мои группы», assign workout/program
- **DoD:** коуч приглашает атлета, создаёт группу, назначает программу.

**Sprint 3 (2 нед): Athlete Mobile + Logging**
- Expo RN: auth, navigation, theme
- Today's workout screen (структурированный, scaling)
- Result logging (тап + ввод метрик)
- History view (личные результаты, PRs)
- **DoD:** атлет видит сегодняшнюю тренировку, логирует за 30 сек, видит историю.

**Sprint 4 (2 нед): Video Upload & Review**
- Cloudflare Stream интеграция
- Mobile: video upload с background queue + retry
- VideoSubmission привязан к workout + movement
- Coach web UI: video review queue
- Coach ответ: текст / voice / video
- **DoD:** атлет за 2 тапа отправляет видео, коуч получает в очередь, отвечает.

**Sprint 5 (1-2 нед): Billing + Notifications + Polish**
- Stripe Checkout: $10/мес Basic
- Stripe Customer Portal
- 7-day trial без карты
- Resend: welcome, invitations, password reset, weekly digest
- Expo Push: новый workout, video reviewed, daily reminder
- Cron: daily log reminder, weekly digest для коуча
- Sentry, bug fixes
- **DoD:** end-to-end flow работает без ручного вмешательства.

**Критерий выхода Phase 1:**
- 5+ платящих коучей (после trial)
- $50+ MRR
- 1-2 недели real-world обкатки
- Critical bugs устранены

### Phase 1.5: Polish + Сербский (~2-3 недели)

- Перевод UI на сербский (AI + native review)
- Polish по реальному feedback
- Marketing landing на 3 языках
- PostHog + базовая coach аналитика (PR графики, missed workouts)

**Критерий выхода:** ~10 платящих коучей, $100 MRR, активный feedback loop.

### Phase 2: AI Form Review + PRO tier (~4-6 недель)

**Критерий входа:** $200+ MRR ИЛИ явный pull за AI.

- Pose estimation pipeline (MediaPipe или Replicate API)
- Async worker: видео → keypoints → flagged moments
- LLM (Claude) для drafts фидбека по timestamps
- Coach UI: timeline с pre-flagged moments
- **PRO tier $20/мес с AI**

**Критерий выхода:** PRO conversion ≥15% от Basic.

### Phase 3: Расширение (~4-6 недель)

**Критерий входа:** $1k+ MRR.

Выбираем по данным:
- **Опция A:** Per-athlete pricing ($10 base + $1 за каждого активного атлета сверх 10) — лучшая маржа
- **Опция B:** Marketplace платежи (только если EN-рынок, в RU/CEE — Stripe Connect проблематичен)

Также: advanced analytics, intake forms, onboarding polish.

### Phase 4: Box Features (через год+)

**Критерий входа:** явный demand от владельцев боксов (несколько коучей одного бокса).

- Multi-coach org
- Class scheduling, attendance
- Box-level subscription ($150-200/мес)
- Member management

---

## 6. CLAUDE.md, Skills & Prototyping Workflow

### Layout файлов агентов

```
crossfit/
├── CLAUDE.md                    # инструкции Claude для всего проекта
├── .claude/
│   ├── settings.json            # permissions, env, hooks
│   └── skills/
│       ├── new-nest-module.md   # шаблон создания NestJS module
│       ├── new-prisma-entity.md # entity + миграция
│       ├── i18n-translate.md    # workflow добавления строк
│       └── stripe-webhook.md    # локальное тестирование Stripe
├── apps/web/CLAUDE.md           # web-специфичные правила
├── apps/api/CLAUDE.md           # NestJS-специфичные правила
└── apps/mobile/CLAUDE.md        # RN-специфичные правила
```

### Корневой CLAUDE.md — что должен содержать

- Tech stack overview (Next + Expo + Nest + Prisma + Postgres)
- **Жёсткие правила:**
  - Деньги ВСЕГДА в `_minor_units` (integer). Никаких float.
  - Все длительности в `_seconds` (integer), веса в `_grams`, расстояния в `_meters`
  - i18n строки ТОЛЬКО через `packages/i18n`, никаких hardcoded user-facing strings
  - Integration тесты гонят на реальной БД (testcontainers), НЕ мочат
  - Никаких raw SQL — всё через Prisma
  - DTO с zod-схемой на каждом контроллере
- Module structure (ссылка на §4)
- Стиль кода (eslint config указан, не повторяем)
- Workflow для типичных задач: добавить entity, добавить i18n строку, добавить module

### Custom skills

**Создаём только когда видим повторяющуюся работу 3+ раз.** Не упреждающе. Стартовый набор (2-3 штуки):
- `new-nest-module.md` — генератор NestJS module с DTO/service/controller/test
- `new-prisma-entity.md` — добавление entity в schema + миграция + типы в shared
- `i18n-translate.md` — добавление UI-строки на 3 языках с проверкой консистентности

### Prototyping Workflow (Phase 0 deliverable)

Правильный порядок:

1. **Excalidraw** — low-fi flows (1 день, 8-12 экранов).
   *Артефакт:* `docs/design/flows/*.excalidraw`
   *Цель:* понять навигацию ДО кода.

2. **`frontend-design` скилл** — hi-fi прототипы 5-7 key screens (2-3 дня).
   *Артефакт:* `docs/design/prototypes/*.tsx`
   *Цель:* реальный React + Tailwind код для дальнейшей интеграции.

3. **`impeccable` скилл** — ревью прототипов: UX-проблемы, anti-patterns, accessibility, визуальная иерархия.
   *Артефакт:* комментарии + правки к прототипам.

4. **Iterate** до approval.

5. **Implementation в проекте** (Sprint 1+).

**НЕ используем:** Figma (overkill для соло MVP), v0.dev (опционально, если хочешь альтернативу `frontend-design`).

---

## 7. Risk Register

| Риск | Вероятность | Влияние | Mitigation |
|---|---|---|---|
| Валидация fails (NO-GO) | Средняя | Высокое | 2 недели разговоров ДО кода, готовность к pivot |
| Coach onboarding friction | Высокая | Высокое | Trial без карты, magic link invitations |
| Cloudflare Stream costs неконтролируемы | Низкая | Среднее | Лимиты на upload в Basic (20 видео/мес) |
| Stripe не работает в Сербии для коуча | Низкая | Среднее | Проверить заранее, fallback на bank transfer |
| Соло выгораю на 5 спринте | Средняя | Высокое | Checkpoints каждые 2 недели, право остановиться и продать as-is |
| TRNR закрывает CrossFit-gap (добавляет наш differentiator) | Низкая | Высокое | Двигаемся быстро (AI form review недостижим за 6 мес+), multilingual захвачен, Hyrox-mode уникален |
| Switching cost у TRNR-клиентов высокий | Высокая | Среднее | Целевая аудитория = коучи на Excel/WhatsApp, **не** отбор у TRNR. CSV/Sheets import-tool в v2 |
| Конкурент копирует одну фичу | Низкая | Низкое | 8 differentiation axes: копирование одной не убирает остальные |
| CrossFit market сжимается (-32% Open YoY) | Подтверждена | Среднее | Расширение на functional fitness + Hyrox (растущий) + не-affiliated залы |

---

## 8. Definition of Success

| Метрика | 3 месяца | 6 месяцев | 12 месяцев |
|---|---|---|---|
| Платящих коучей | 5 | 12 | 20-30 |
| MRR | $50 | $120 | $250-400 |
| Активных атлетов | 25 | 60 | 100-150 |
| Год. чистая прибыль | — | — | **$1000-1500** ✅ цель |

---

## 9. Open Questions (TBD)

Эти вопросы остаются не закрыты и должны быть разрешены до/во время Phase 0:

1. **RU/Serbian-конкуренты проверены 2026-05-17 (main session).** Main RU competitor: TRNR (trnr.ru, ~1000₽/мес, generic exercise constructor). Близкие: Simple Fit, InSkill, Trainero. Балканские: Treniraj Lako (generic Balkan-localized), FitKofer, Muscle Mind. **Hyrox-specific в RU/Serbian — gap** (FITR English-only). Наше позиционирование — 8 differentiation axes vs TRNR (см. §1).
2. **Точная цена в RU рублях** — нужно market research после первых разговоров с RU-коучами.
3. **Stripe Connect Serbia availability** — confirmed/unconfirmed? Нужно проверить на сайте Stripe.
4. **Local payment gateway для v3 / RU-рынка** — YooKassa / Tinkoff / СБП? Решаем после Phase 2.
5. **Выбор i18n библиотеки точный** — next-intl vs react-i18next. По умолчанию next-intl (мейнстрим в App Router).
6. **Push notifications на iOS** — APNs через Expo требует Apple Developer аккаунт ($99/год). Подтверждено в бюджете.
7. **Custom skills конкретный набор** — финализируем после первых 2-3 недель работы (по реальным повторам).
8. **Migration path для коуча с TRNR/Excel** — строить CSV/Sheets import-tool в MVP или v2? Влияет на conversion из uninstalled competitors.
9. **Размер addressable market** для CrossFit + Hyrox-коучей в RU/Serbian — критично для Phase 0 validation. Гипотеза: 100-500 RU + 50-100 Serbian.
10. **CrossFit movement library content** — собирать из YouTube embeds, использовать external (MovementVault), или crowdsource из early coach users? Влияет на Sprint 1 timeline.

---

## Footer

**Этот документ — результат коллаборативной brainstorming-сессии**, основанной на:
- Анализе рынка CrossFit coaching SaaS (выполнен 2026-05-17, GO-NOGO recommendation: PIVOT — implemented)
- Поэтапном переборе аудитории, продукта, стека и архитектуры
- Honest рекалибровке после feedback от user (Сербия-рынок, $10 цена, RN вместо PWA, расширение на не-affiliated залы)

**Следующий шаг:** user reviews этот spec → корректировки → `superpowers:writing-plans` skill для детального implementation plan на Phase 0 + Phase 1.

**Связанные документы (будут созданы в Phase 0):**
- `docs/design/flows/` — Excalidraw user flows
- `docs/design/prototypes/` — hi-fi React/Tailwind прототипы
- `CLAUDE.md` — корневые инструкции для Claude
- `.claude/skills/` — custom workflows для повторяющихся задач
