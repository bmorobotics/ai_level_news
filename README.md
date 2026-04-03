# AI Level News

**AI destekli, kişiselleştirilmiş, seviyeye göre sadeleştirilmiş haber öğrenme platformu.**

Güncel haberleri CEFR seviyelerine (A1–C1) göre sadeleştirip sunar. Kullanıcılar aynı haberi farklı seviyelerde okuyabilir, kelime öğrenebilir ve quiz çözebilir.

> **Rakip:** [newsinlevels.com](https://www.newsinlevels.com) — biz bunun AI-native, kişiselleştirilmiş, otomatik versiyonuyuz.

---

## İçindekiler

- [Mimari](#mimari)
- [Repo Yapısı](#repo-yapısı)
- [Hızlı Başlangıç](#hızlı-başlangıç)
- [Ortam Değişkenleri](#ortam-değişkenleri)
- [Deploy](#deploy)
- [Geliştirme Akışı](#geliştirme-akışı)

---

## Mimari

```
┌─────────────────────────────────────────────────────────┐
│                     Flutter Mobile App                   │
│              (iOS + Android, Riverpod + GoRouter)        │
└──────────────────────────┬──────────────────────────────┘
                           │ HTTPS / REST
┌──────────────────────────▼──────────────────────────────┐
│                   FastAPI Backend (Python)               │
│         Auth · Feed · Articles · Quiz · Users           │
└────┬──────────────┬───────────────────┬─────────────────┘
     │              │                   │
  PostgreSQL      Redis            ARQ Worker
  (veri)        (cache +         (arka plan görevler)
                rate limit)
                           │
              ┌────────────▼────────────┐
              │      Agents Paketi       │
              │  Collector · Parser ·   │
              │  Simplifier · Quiz Gen  │
              └────────────┬────────────┘
                           │
              Claude API · OpenAI · NewsAPI
```

**CEFR Seviyeleri:** A1 → A2 → B1 → B2 → C1

Her haber ilk istekte kullanıcının seviyesinde üretilir. Diğer seviyeler ilk talep anında on-demand üretilir (lazy generation → LLM maliyeti ~5x azalır).

---

## Repo Yapısı

Bu mono-repo, üç git submodule içerir:

```
ai_level_news/
├── backend/        → ailevel_backend  (FastAPI + ARQ)
├── agents/         → ailevel_agents   (collectors + AI)
├── mobile/         → ailevel_mobile   (Flutter)
├── infra/
│   ├── docker-compose.yml
│   ├── docker-compose.dev.yml
│   └── .github/workflows/ci.yml
├── docs/
│   ├── ROADMAP.md
│   └── CHANGELOG.md
└── CLAUDE.md       (mimari talimat dosyası)
```

### Submodule'leri Klonlamak

```bash
# Repo + tüm submodule'ler
git clone --recurse-submodules https://github.com/bmorobotics/ai_level_news.git

# Zaten klonladıysanız
git submodule update --init --recursive
```

---

## Hızlı Başlangıç

### Gereksinimler

| Araç | Versiyon |
|------|---------|
| Docker + Docker Compose | 24+ |
| Python | 3.11+ |
| uv | latest |
| Flutter | 3.19+ |
| Node.js | (sadece CI için) |

### 1. Ortam Değişkenlerini Hazırla

```bash
cp backend/.env.example .env
# .env dosyasını düzenle (aşağıya bakın)
```

### 2. Docker ile Başlat (önerilen)

```bash
cd infra

# Production benzeri ortam
docker compose up --build

# Geliştirme modu (hot-reload + port expose)
docker compose -f docker-compose.yml -f docker-compose.dev.yml up --build
```

Servisler:

| Servis | URL |
|--------|-----|
| API | http://localhost:8000 |
| API Docs | http://localhost:8000/docs |
| PostgreSQL | localhost:5432 |
| Redis | localhost:6379 |

### 3. DB Migration

```bash
cd backend
uv run alembic upgrade head
```

### 4. Flutter'ı Başlat

```bash
cd mobile
flutter pub get
flutter run
```

---

## Ortam Değişkenleri

Tüm değişkenler `backend/.env.example` dosyasında açıklamalıdır. Kritik olanlar:

| Değişken | Açıklama |
|----------|---------|
| `DATABASE_URL` | PostgreSQL bağlantısı (`postgresql+asyncpg://...`) |
| `REDIS_URL` | Redis bağlantısı |
| `ANTHROPIC_API_KEY` | Claude API anahtarı (birincil LLM) |
| `OPENAI_API_KEY` | OpenAI anahtarı (yedek LLM) |
| `NEWSAPI_KEY` | NewsAPI.org anahtarı |
| `JWT_SECRET` | 64+ karakterlik rastgele string |
| `CLOUDFLARE_R2_*` | Görsel CDN (Phase 2+) |

---

## Deploy

### AWS ECS (önerilen)

Bkz. [`docs/ROADMAP.md`](docs/ROADMAP.md) — Phase 5 deployment adımları.

Genel akış:
1. `docker build` → ECR'ye push
2. `alembic upgrade head` (migration job)
3. ECS Service güncelle (rolling deploy)
4. Flutter: `flutter build ipa` / `flutter build appbundle`

### GCP Cloud Run

```bash
gcloud run deploy ailevel-api \
  --image gcr.io/PROJECT/ailevel-backend:latest \
  --platform managed \
  --region us-central1 \
  --set-env-vars "ENVIRONMENT=production"
```

### CI/CD

GitHub Actions workflow: [`infra/.github/workflows/ci.yml`](infra/.github/workflows/ci.yml)

- `push → main/develop`: lint + test + Flutter analyze
- Secrets: `DATABASE_URL`, `REDIS_URL` CI ortamında otomatik sağlanır

---

## Geliştirme Akışı

```bash
# Yeni feature
git checkout -b feature/my-feature

# Backend — lint + test
cd backend
uv run ruff check --fix . && uv run ruff format .
uv run pytest tests/ -v

# Flutter — analiz
cd mobile
flutter analyze
flutter test
```

Branch stratejisi: `main` (prod) → `develop` → `feature/*` / `fix/*`

---

## Lisans

Özel yazılım. Tüm haklar saklıdır.
