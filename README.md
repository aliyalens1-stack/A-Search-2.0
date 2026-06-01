# A-Search 2.0 — Auto Inspection & Marketplace Platform

> Полная платформа для удалённой проверки подержанных автомобилей независимыми инспекторами + marketplace мастерских и сервисов.
> Stack: **FastAPI** (backend) · **Expo SDK 54** (mobile) · **Vite + React** (web-app + admin) · **MongoDB** · **Stripe Connect**.

---

## 🚀 Быстрый старт

```bash
git clone https://github.com/aliyalens1-stack/A-Search-2.0.git /opt/app && cd /opt/app
bash scripts/bootstrap.sh --all
```

Откройте `http://localhost:8001/api/health` — должно вернуться `{"status":"ok","db":"connected"}`.

Подробности — в [`docs/bootstrap/QUICK_START.md`](docs/bootstrap/QUICK_START.md).

---

## 📚 Документация

| Файл | Что внутри |
|---|---|
| **[`docs/audit/DEEP_ARCHITECTURE_AUDIT_2026_06_01.md`](docs/audit/DEEP_ARCHITECTURE_AUDIT_2026_06_01.md)** | Глубокий технический аудит всей архитектуры: backend, mobile, web-app, admin, кабинет инспектора, обрывы, недочёты, mocked-flows, приоритизированный список фиксов |
| [`docs/bootstrap/QUICK_START.md`](docs/bootstrap/QUICK_START.md) | Подробный гайд по развёртыванию (Emergent pod / VPS / локально) |
| [`docs/user-guide/README.md`](docs/user-guide/README.md) | **Гид для клиента** (без техники) — как работает сервис, 60 точек проверки, скриншоты, PDF |
| [`docs/inspector-logic/README.md`](docs/inspector-logic/README.md) | Техническая логика инспекции: lifecycle, шаблон, OCR, evidence-gaps, скоринг |
| [`docs/architecture.md`](docs/architecture.md) | Архитектурный обзор |
| [`docs/ROADMAP.md`](docs/ROADMAP.md) | Roadmap по фазам и спринтам |
| [`memory/PRD.md`](memory/PRD.md) | Product Requirements Document |
| [`memory/BERLIN_PILOT_PLAYBOOK.md`](memory/BERLIN_PILOT_PLAYBOOK.md) | Berlin Pilot — синтетический walkthrough 4 ролей |
| [`memory/FROZEN_MODULES.md`](memory/FROZEN_MODULES.md) | Замороженные модули (не трогать без явного решения) |

---

## 🏗 Структура репозитория

```
.
├── backend/              FastAPI монолит — 332 .py, 30+ доменов, ~140 routers
│   ├── server.py         главный entry с lifecycle + middleware
│   ├── app/              30+ доменных модулей (inspections, marketplace, escrow, etc.)
│   ├── requirements.txt  138 пакетов
│   └── seed_*.py         10+ seed-скриптов
├── frontend/             Expo SDK 54 mobile (+ web bundle)
│   ├── app/              expo-router file-based, 155 экранов
│   ├── src/              services / hooks / context / i18n
│   └── multi-launch.sh   запуск Expo + Vite + proxy
├── web-app/              Vite + React 18 — public + customer + provider + inspector
│   └── src/pages/        104 страницы (customer/22, inspector/13, provider/10, public/18, etc.)
├── admin/                Vite + React 18 — admin panel
│   └── src/pages/        93 страницы (operations, automation, marketplace, finance, etc.)
├── shared/               кросс-проектные types/contracts
├── docs/                 техническая документация + аудиты + bootstrap + user-guide
├── memory/               PRD, ADR, Berlin Pilot Playbook, frozen modules
├── scripts/              bootstrap.sh + утилиты
├── tests/                pytest + chaos tests
└── test_reports/         отчёты testing_agent
```

---

## 🔑 Test credentials (после `--seed`)

| Роль | Email | Password |
|---|---|---|
| Admin | `admin@autoservice.com` | `Admin123!` |
| Customer | `customer@test.com` | `Customer123!` |
| Provider | `provider@test.com` | `Provider123!` |
| Inspector | `inspector@autoservice.com` | `Inspector123!` |

⚠️ Production — обязательно сменить через `JWT_SECRET=$(openssl rand -hex 32)` + новый ADMIN_PASSWORD.

---

## 🌐 Ключевые URL после bootstrap

| URL | Что |
|---|---|
| `http://localhost:8001/api/health` | Backend health |
| `http://localhost:8001/api/system/health` | Backend + orchestrator + feedback |
| `http://localhost:8001/docs` | Swagger UI (FastAPI auto-docs) |
| `http://localhost:3000/` | Expo dev / reverse proxy |
| `http://localhost:3002/` | Web-app (Vite) — если запущен multi-launch |
| `http://localhost:3003/` | Admin (Vite) — если запущен multi-launch |
| `http://localhost:3001/m` | Expo static web bundle |

---

## 🎯 Что сделано (high-level)

✅ Sprint 1-9 + Wave 1-Ε:
- Marketplace + matching v2 (density-aware dispatch)
- Inspection v2 (60-point checklist, гайдед-камера, OCR Gemini, evidence-gaps)
- Auto-import (EU→Post-Soviet concierge)
- Service marketplace (9 категорий, exchange, dispatch)
- Escrow + Stripe Connect Express (sandbox)
- Disputes (open/resolve + admin queue + timeline)
- Trust + reviews (blind-reveal)
- 2FA (TOTP)
- Auth V2 (JWT + refresh + password reset)
- Orchestrator + Demand Predictor (sklearn + EWMA fallback)
- Governance layer (37 endpoints)
- 3-language i18n (ru / de / en) для PDF и customer-view
- Vehicle Memory + watchlist + market searches
- Inspector cabinet (8 endpoints) + journey analytics
- Berlin Pilot substrate (90% ready)

⬜ Не закрыто (см. [DEEP_ARCHITECTURE_AUDIT](docs/audit/DEEP_ARCHITECTURE_AUDIT_2026_06_01.md) для деталей):
- Web-app + admin Vite — не в supervisor-конфиге (197 страниц физически недоступны)
- Live Stripe Connect activation
- Real email provider (Resend / SendGrid)
- OCR (нужен `EMERGENT_LLM_KEY`)
- Redis (orchestrator deg degraded без него)
- mongodump cron
- CI/CD (.github/workflows/)
- Wave Ζ Admin Oversight P0
- Wave Η Trust + Retention
- Wave Θ i18n/UX polish (4 RU-only страницы в web-app)
- Wave Ι Production Hardening

---

## 🧪 Тесты

```bash
cd backend
python test_trust_e2e.py           # trust + reviews + blind-reveal
python test_disputes_e2e.py        # disputes flow
python test_stripe_connect_e2e.py  # Stripe Connect sandbox
python test_sprint8_ops_e2e.py     # ops alerts + push
python test_pdf_photo_grid.py      # PDF photo grid
```

CI/CD пока не настроен — см. P1 фиксы в аудите.

---

## 📦 Что в `docs/`

### Технические аудиты
- `audit/DEEP_ARCHITECTURE_AUDIT_2026_06_01.md` — главный аудит, **читать первым**
- Прочие `AUDIT_*.md` в `audit/archive/` — историческая летопись

### Гайды
- `bootstrap/QUICK_START.md` — bootstrap всех окружений
- `user-guide/README.md` — клиентский гид без техники + скриншоты
- `inspector-logic/README.md` — техническая логика инспекции

### Roadmap и архитектура
- `architecture.md`, `ROADMAP.md`, `roadmap/wave-*.md`, `q1/*`

---

## 🤝 Контрибуция

См. `memory/FROZEN_MODULES.md` — список модулей, которые **нельзя трогать** без явного решения owner'а (Stripe / Stripe Connect / Marketplace Loop / Trust / Escrow / Disputes / Observability / Funnel / Provider Responsiveness / Inspector Analytics / Auth V2).

Pull request'ы welcome для всего остального.

---

## 📄 Лицензия

Proprietary. Все права защищены.

---

_README актуален на 2026-06-01._
