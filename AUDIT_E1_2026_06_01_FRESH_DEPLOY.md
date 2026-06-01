# AUDIT — Fresh Deploy 2026-06-01

> Свежий деплой репозитория `aliyalens1-stack/auuuurot` в чистый Emergent container.
> Аудит выполнен E1 после полного восстановления окружения.
> Цель: понять, что реально работает, что сломано/MOCKED, какие следующие шаги.

---

## 0. TL;DR

| Слой | Состояние |
|---|---|
| Backend (FastAPI, 332 .py, ~140 routers, ~621 endpoints) | ✅ **RUNNING** на `:8001`, db connected |
| Mobile (Expo SDK 54, 155 экранов) | ✅ **RUNNING** на `:3000`, рендерит лендинг |
| MongoDB | ✅ **RUNNING** (`mongodb://localhost:27017`, db `auuuurot_database`) |
| Redis | ⚠️ **NO-OP fallback** (не установлен в pod — не блокер; orchestrator работает в degraded mode) |
| NestJS legacy | 🔕 **DISABLED** (`NESTJS_ENABLED=0`, fallback на FastAPI native — корректно) |
| Web-app (Vite) | ⏸ **не запущен** (supervisor конфиг только Expo) |
| Admin (Vite) | ⏸ **не запущен** (supervisor конфиг только Expo) |
| Auth (admin / customer / provider / inspector) | ✅ login возвращает JWT + accounts |
| Stripe Connect | 🧪 **sandbox sentinel** (`sk_test_emergent`, `STRIPE_CONNECT_ENABLED=0`) |

**Главный вывод:** ядро (backend + mobile + Mongo) живо, запускается и отвечает.
Платформа **уже за пределами MVP** — это зрелый marketplace с 30+ доменами:
inspections / auto-import / marketplace / matching / disputes / escrow / 2FA / trust / pricing v1+v2 / orchestrator / push / referrals / retention.
Совокупно сделано **9 спринтов + Wave 1–Ε**; следующий приоритет по словам владельца — не код, а **Berlin Pilot** (первый реальный клиент).

---

## 1. Что было сделано в этом деплое

1. Клонирован репозиторий `https://github.com/aliyalens1-stack/auuuurot` в `/tmp/auuuurot_repo`.
2. Через `rsync --delete --exclude='.git' --exclude='.emergent' --exclude='*/node_modules'` синхронизирован в `/app`. Сохранены платформенные папки `.git`, `.emergent` (image `expo_mongo_base_image_cloud_arm:release-29052026-1` совпадает).
3. **Восстановлены `.env` файлы** (их нет в репо, защита от утечек):
   - `/app/backend/.env`: `MONGO_URL`, `DB_NAME=auuuurot_database`, `JWT_SECRET`, `ADMIN_EMAIL`, `ADMIN_PASSWORD`, `STRIPE_API_KEY=sk_test_emergent`, `NESTJS_ENABLED=0`.
   - `/app/frontend/.env`: `EXPO_PUBLIC_BACKEND_URL`, `EXPO_PACKAGER_PROXY_URL`, `EXPO_PACKAGER_HOSTNAME` (привязаны к preview-URL контейнера).
4. Доустановлены пропущенные dependencies: `pip install -r requirements.txt` (138 пакетов), `yarn add react-i18next i18next`.
5. `sudo supervisorctl restart backend expo` → оба сервиса `RUNNING`.
6. Verified: `GET /api/health` → `{"status":"ok","db":"connected"}`, `POST /api/auth/login` (admin) → JWT возвращается, mobile landing рендерится.

---

## 2. Структура репозитория

```
/app
├── backend/                FastAPI монолит (332 .py, ~140 routers)
│   ├── server.py           1500+ строк — главный entry, include_router'ы для всех доменов
│   ├── app/                30+ доменов (см. ниже)
│   ├── seed_*.py           10+ seed-скриптов (berlin pilot, providers, services, etc.)
│   └── test_*_e2e.py       e2e тесты на ключевые домены (trust, disputes, stripe connect, sprint8)
├── frontend/               Expo SDK 54 mobile (+ web bundle)
│   ├── app/                expo-router file-based (155 .tsx routes)
│   ├── src/                services / context / hooks / components / i18n / utils
│   └── web-build/          pre-built static export (используется multi-launch.sh)
├── web-app/                Vite + React 18 — публичный лендинг + dashboard
├── admin/                  Vite + React 18 — админская панель
├── shared/                 кросс-проектные types/contracts
├── audit/                  старые JSON/MD аудиты (R3, journey, sla)
├── docs/                   roadmap + ADR + i18n + architecture
├── memory/                 33 MD-документа (PRD, Phase 0-9 closures, Sprint summaries,
│                           Berlin Pilot Playbook, FROZEN_MODULES)
├── tests/                  python pytest (стандартный)
├── test_reports/           отчёты от testing_agent
├── AUDIT_*.md              30+ исторических аудитов (старые fresh-deploy reports)
└── *.json, .gitconfig, .gitignore
```

### 2.1. Backend домены (`/app/backend/app/`)

| Домен | Назначение |
|---|---|
| `core/` | config, db, security, redis, geo, hot_indexes, lifespan, metrics, proxy |
| `system/` | auth, auth_v2, health, system, telemetry, compat, realtime, support_tickets, password_reset |
| `two_factor/` | TOTP 2FA (`/api/auth/2fa/*`) |
| `marketplace/` | quick_request, providers, matching, zones, requests, cities, partner_register, auction, clusters |
| `matching_v2/` | density-aware dispatch (Sprint 1) |
| `auto_requests/` | core domain — car_requests + inspection_jobs (1:N), media, candidates, inspector_stats |
| `auto_import/` | EU→Post-Soviet concierge import service |
| `car_selection/` + `car_selection_thread/` | advisory car-pick workflow + thread |
| `offer_packages/` | immutable commercial deliverables |
| `inspection/` + `inspections/` | report v2 (section-based) + Berlin Launch B1 |
| `inspector/` | cabinet, timeline, contact, offline_replay, journey_analytics |
| `service_marketplace/` | unified 9-category exchange (customer/provider/admin/public/geo/dispatch/notifications) |
| `service_chat/` | polling-based chat + anti-bypass + admin moderation |
| `escrow/` | service_payments + provider_subscriptions + revenue dashboard |
| `payments/` | Stripe checkout simple + snapshot + PayPal + packages |
| `disputes/` | open/resolve + admin queue + timeline (Sprint 6) |
| `provider_trust/` | reviews + reputation (Sprint 5 blind-reveal) |
| `integrations/` | Stripe Connect Express + admin credentials + webhook |
| `pricing/` | v1 (tiers, projection) + v2 (density-aware), customer quotes |
| `orchestrator/` | demand→action chains, feedback loop, strategy optimizer, ML predictor |
| `ml/` | DemandPredictor (sklearn-based + EWMA fallback) |
| `governance/` | 37 endpoints (demand-push, flow control, revenue A/B, monetization) |
| `admin/` | dashboard, alerts, control_tower, partner_verifications, ops_alerts, workers, contact_audit, reputation, stripe_settings |
| `provider/` | router + governance_mirror + onboarding |
| `customer/` | customer-facing endpoints |
| `chat/` | canonical chat + legacy |
| `notifications/` | projector + customer_pipeline + Postmark webhook |
| `vehicles/` | Vehicle Memory MVP + public_memory + ingest + refresh + watchlist + market_searches |
| `packages/` | credits-based economy (1/3/5 inspections) |
| `referrals/`, `retention/`, `push/`, `market_playbooks/`, `growth/` | growth engine (Sprints 29-33) |
| `geo/` | countries + cities + topology + coverage_projection |
| `parsers/` | mobile.de car-link parser (Berlin Launch B2) |
| `observatory/` + `customer_continuity/` + `customer_cognition/` | restrained read-only cognition surfaces |
| `runtime_ledger/` | append-only continuity-topology trace |
| `reputation/`, `assignments/`, `ops_map/`, `intelligence/`, `performance/`, `revenue/`, `billing/`, `auction/` | оперативные подсистемы |
| `service_chat/`, `service_marketplace/`, `escrow/` | Sprint 3A-4 — escrow + chat + timeline |

### 2.2. Mobile (`/app/frontend/app/`)

155 экранов, ключевые ветки:

- `(tabs)/` — bottom-tab: home / requests / quotes / reports / garage / services / create / profile
- `auto-request/` — главный flow создания заявки (choose / create / [id] + 9 internal components)
- `auto-import/` — concierge импорт авто
- `booking/` — confirm / payment / live-tracking / success / repeat / summary
- `car-selection/` + `car-selection-inbox` — подбор авто
- `chat/` — личный + service chat
- `inspector/` — verification + analytics + jobs
- `provider/` — workbench, dashboard
- `admin/` — coverage, partner-verifications, car-selection
- `2fa-verify`, `login`, `register`, `verify-email`, `forgot-password` — auth flow
- `marketplace/`, `disputes/`, `garage/`, `notifications/`, `settings/`, `wallet/`, `vehicle/`, `watchlist/` — основные разделы

### 2.3. i18n

RU (primary) / EN / DE. См. `/app/frontend/src/i18n/` + `/app/web-app/src/i18n/locales/` + `/app/memory/PHASE_5_I18N_FREEZE.md` + `/app/memory/I18N_MIGRATION_PROGRESS.md`.

---

## 3. Состояние сервисов

```
$ supervisorctl status
backend                          RUNNING   pid 1271
expo                             RUNNING   pid 1806
mongodb                          RUNNING   pid 536
nginx-code-proxy                 RUNNING   pid 532
code-server                      RUNNING   pid 534
```

### Endpoints sanity-check
| URL | Ответ |
|---|---|
| `GET /api/health` | `{"status":"ok","db":"connected","nestjs":"disabled"}` ✅ |
| `GET /api/system/health` | `{"status":"ok","orchestratorAlive":true,"feedbackAlive":true,...}` ✅ |
| `POST /api/auth/login` (admin) | JWT + accounts + `mustEnroll2FA:true` ✅ |
| Mobile landing (`https://...preview.emergentagent.com`) | render OK ("Don't buy a car blind" + Find/Inspect/Become inspector CTAs) ✅ |

### Background loops (из логов)
- ✅ Orchestrator cycle (10s) — `Orchestrator cycle #1: 59 actions across 15 zones`
- ✅ Pre-engagement triggers — `zone=tartu-kesklinn pressure=3.00 predicted=6.0 supply=2`
- ✅ Feedback processor + Strategy optimizer
- ⚠️ Redis unavailable warnings flood (но логика работает, fallback NO-OP)

---

## 4. Test credentials

**File: `/app/memory/test_credentials.md`**

| Роль | Email | Password |
|---|---|---|
| Admin | `admin@autoservice.com` | `Admin123!` |
| Customer | `customer@test.com` | `Customer123!` |
| Provider | `provider@test.com` | `Provider123!` |
| Inspector | `inspector@autoservice.com` | `Inspector123!` |

**⚠️ Note:** `mustEnroll2FA:true` для admin при login — у админа активирована политика обязательного 2FA enrollment (Sprint Ε.5 / 2FA TOTP). См. `/app/backend/app/two_factor/`.

---

## 5. Что сделано (roadmap status, по `/app/memory/PRD.md` + `BERLIN_PILOT_PLAYBOOK.md`)

| Wave / Sprint | Статус | Содержание |
|---|:---:|---|
| Sprint 5 — Trust & Retention | ✅ | reviews + reputation + trust cards (blind-reveal) |
| Sprint 6 — Disputes Layer | ✅ | open/resolve, admin queue, timeline |
| Sprint 7 — Stripe Connect Express | ✅ (sandbox) | onboarding, escrow PaymentIntent, Transfer, Refund, webhooks |
| Sprint 8 — Firebase Realtime + Ops | ✅ | push + ops_alerts |
| Sprint 9 — Stabilization & Hardening | ✅ | compound indexes, observability, prod_readiness |
| Wave 1 — Admin/Web Build | ✅ | (2026-05-29) |
| Wave 2 — Marketplace Supervision | ✅ | Bid / AutoBid / Boost / Withdrawal / Zone Ops audits |
| Wave 3 — Provider Operations Center | ✅ | Unified provider cards + Topology + freeze/unfreeze |
| Wave Δ — Web ↔ Mobile bridge | ✅ | `/service-marketplace`, BidModal, NewServiceRequest, i18n RU/EN/DE |
| Wave Ε — Customer flows (web P0) | ✅ (5/6) | MyServiceRequests, Accept Bid, Disputes UI, Auto-Import, 2FA TOTP |
| Wave Ζ — Admin oversight (P0) | ⬜ | _не начато (правильно: ждать Berlin Pilot)_ |
| Wave Η — Trust + Retention | ⬜ | следующая итерация |
| Wave Θ — i18n/UX polish | ⬜ | 4 страницы web-app ещё на хардкоженном RU |
| Wave Ι — Production Hardening | ⬜ | live Stripe + backup cron + monitoring |
| Berlin Pilot Readiness | 🟡 90% | substrate frozen, нужен реальный customer |

---

## 6. Что НЕ работает / risk register

### 6.1. Red flags
- ❌ **Web-app + Admin не запускаются** в текущей supervisor-конфигурации. `package.json:start = bash multi-launch.sh`, но supervisor вызывает `yarn expo start --tunnel --port 3000` напрямую. Решение: либо запускать multi-launch вручную, либо менять supervisor (но он `READONLY`).
- ❌ **Redis отсутствует** — orchestrator и rate-limit в NO-OP fallback. Не блокер для money flows, но degraded performance.

### 6.2. Yellow flags
- ⚠️ **`JWT_SECRET`, `ADMIN_PASSWORD`** — defaults сейчас, для production обязательно сменить.
- ⚠️ **`STRIPE_API_KEY=sk_test_emergent`** — sentinel. Реальный ключ заливается через admin UI в `integration_credentials.stripe` (см. PRODUCTION_READINESS.md §2).
- ⚠️ **`STRIPE_CONNECT_ENABLED=0`** — sandbox mode. Перед live: Stripe Connect Express activation + webhook configuration + smoke test.
- ⚠️ **Backup cron не настроен.** mongodump каждые 6 часов рекомендован в `PRODUCTION_READINESS.md`, но не реализован.
- ⚠️ Frontend bundle: `app.json` имеет `"baseUrl": "/m"` и `"output": "single"` — Expo web bundle ожидается mounted at `/m` (multi-proxy paradigm).

### 6.3. Green (FROZEN per `/app/memory/FROZEN_MODULES.md`)
**НЕ ТРОГАТЬ без явного решения владельца:**
Stripe / Stripe Connect / Marketplace Loop / Trust / Escrow / Disputes / Observability / Funnel / Provider Responsiveness / Inspector Analytics / Auth V2.

---

## 7. Качество кода (быстрый снимок)

- **Backend**: 332 .py файла, монолит ~250к строк, разрезан на 30+ доменных модулей, активная политика "C-extractions" (Sprint 21 C5-C16 — auth/health/system/marketplace/orchestrator вынесены из server.py).
- **Server.py**: 1500+ строк, в основном include_router + middleware (observability/rate-limit/idempotency) + lifecycle hooks. Старый код продолжает удаляться в пользу домен-модулей (~360 строк ML удалены в C13).
- **Frontend**: 155 экранов, expo-router, TypeScript strict, packageManager pinned (`yarn@1.22.22`), есть grammar checks (`yarn grammar:check`), есть i18n-audit script.
- **Tests**: `backend_test.py` + 5 sprint-specific e2e (trust, disputes, stripe_connect, sprint8_ops, pdf_photo_grid), `test_result.md` ведётся, есть `test_reports/`.
- **30+ AUDIT_*.md** в корне — историческая летопись каждого деплоя; рекомендую перенести в `/app/audit/archive/` чтобы не засорять root.

---

## 8. Что я рекомендую сделать дальше

### A. P0 (сразу, перед любым новым кодом)
1. **Berlin Pilot synthetic walkthrough** — единственный признак того, что вся цепочка `marketplace → bid → escrow → work → trust → arbitration → payout` работает end-to-end:
   ```bash
   python /app/backend/seed_berlin_pilot.py --with-dispute
   ```
   потом пройти 4 актёров (customer / provider / admin / money) согласно `/app/memory/BERLIN_PILOT_PLAYBOOK.md`.
2. **Запустить web-app и admin локально** (через `yarn dev`) и снять скриншоты — убедиться что они собираются и рендерятся.
3. **Архивировать AUDIT_*.md** из root в `/app/audit/archive/` — 30+ файлов мешают читать репо.

### B. P1 (следующие 1-2 сессии)
4. **Полный backend e2e**: запустить `python test_trust_e2e.py && python test_disputes_e2e.py && python test_stripe_connect_e2e.py && python test_sprint8_ops_e2e.py` — должны быть зелёные, согласно PRODUCTION_READINESS §8.
5. **Mobile smoke**: пройти 4 ключевых flow на mobile (login → create auto-request → view quotes → accept → payment) через `testing_agent`.
6. **i18n parity**: запустить `cd /app/frontend && yarn grammar:check` + `yarn i18n:audit`.
7. **Уточнить supervisor стратегию**: либо включить multi-launch (web-app + admin + expo + proxy на :3000), либо явно зафиксировать что pod запускает только mobile, а web/admin будут жить в отдельных окружениях.

### C. P2 (готовность к live)
8. Stripe Connect Express activation + webhook secret + €1 real escrow test.
9. mongodump cron + S3-бэкап.
10. Сменить `JWT_SECRET` + `ADMIN_PASSWORD` на cryptographically strong.
11. Frozen Wave Ζ — admin oversight P0 (после Berlin Pilot).

---

## 9. Готов идти дальше

Платформа развёрнута, audit зафиксирован. Жду от вас, какой из P0/P1/P2 пунктов брать первым:

- **(A)** Прогнать Berlin Pilot synthetic walkthrough + проверить, что happy-path не сломан.
- **(B)** Запустить все 4 sprint e2e и зафиксировать pass/fail.
- **(C)** Mobile e2e через testing_agent.
- **(D)** Поднять web-app + admin (либо через multi-launch, либо отдельным деплоем).
- **(E)** Открыть конкретный экран / endpoint / баг — назовите, починим.

---

_Аудит сгенерирован E1 · 2026-06-01 · фактический фикс деплоя выполнен в этом же раунде._
