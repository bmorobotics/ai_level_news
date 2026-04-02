# AI Level News — Proje Talimatlari

Bu dosya Claude Code'a projenin tüm katmanlarını nasil insa edecegini anlatan tek kaynak talimattidir.

---

## Proje Ozeti

"AI-destekli, kisisellestirilmis, seviyeye gore sadelesstirilmis haber ogrenme platformu."

Kullanicilar guncel haberleri CEFR seviyelerine (A1–C1) gore sadelesstirilmis sekilde okur. Sistem haberleri otomatik toplar, AI ile yeniden yazar, kullanici ilgi alanina gore siralar.

**Temel prensip:** Her haber 5 seviyede (A1/A2/B1/B2/C1) mevcuttur. Kullanici okurken seviye degistirebilir, kelime anlami ogrenir, quiz cozebilir.

**Rakip:** newsinalevels.com — biz bunun AI-native, kisisellestirilmis, otomatik versiyonuyuz.

**Genel strateji:** Tek Git repo (mono-repo). Basit calis, buyut. Basta mukemmel kurmaya calismak en buyuk hatadir.

---

## Teknoloji Yigini

### Backend
- **Dil:** Python 3.11+ — paket yonetimi `uv` (pip degil)
- **Web Framework:** FastAPI (async, Pydantic v2)
- **Asenkron Kuyruk:** ARQ (async Redis Queue) — Celery degil; FastAPI ile native async uyumlu
- **Veritabani:** PostgreSQL 15 + Redis 7
- **ORM:** SQLAlchemy 2.0 (async) + Alembic
- **Icerik Cekme:** `trafilatura` (birincil) + `readability-lxml` (yedek) — `newspaper3k` kullanma, unmaintained
- **HTTP:** `httpx` (async)
- **Auth:** `PyJWT>=2.8` + `bcrypt` — `python-jose` kullanma, CVE'leri var
- **AI/LLM:** Anthropic Claude API (birincil) + OpenAI (yedek)
- **Linting/Format:** `ruff` — Black + isort ikisini birden replace eder, 100x daha hizli
- **Izleme:** Sentry + OpenTelemetry (FastAPI + ARQ + Redis icin distributed tracing)

### Mobil
- **Framework:** Flutter 3.19+, Dart 3
- **State Yonetimi:** Riverpod 2 (Provider kullanma)
- **HTTP:** Dio
- **TTS:** `flutter_tts`
- **Navigasyon:** GoRouter
- **Yerel Veri:** `Isar` — Hive kullanma, stalled; Isar ayni yazardan, aktif gelistiriliyor
- **Push Bildirim:** Firebase Cloud Messaging (FCM)

### Altyapi
- **Container:** Docker + Docker Compose
- **Bulut:** AWS (ECS + RDS + ElastiCache) veya GCP (Cloud Run + Cloud SQL)
- **Storage:** Cloudflare R2 (gorsel CDN) — daha ucuz, S3 uyumlu
- **CI/CD:** GitHub Actions

### Haber Kaynaklari
- **NewsAPI:** her 10 dakikada (Phase 1)
- **Twitter/X API:** v2 Bearer Token, her 5 dakikada (Phase 3)
- **Ogretmen Girisi:** API endpoint, manuel

---

## Proje Dizin Yapisi

```
ai_level_news/
├── backend/
│   ├── app/
│   │   ├── main.py
│   │   ├── config.py               # Pydantic Settings, .env okuma
│   │   ├── database.py             # SQLAlchemy async engine + session
│   │   ├── models/
│   │   │   ├── enums.py            # PostgreSQL ENUM tipleri (ArticleStatus vs.)
│   │   │   ├── user.py
│   │   │   ├── article.py
│   │   │   ├── article_version.py
│   │   │   ├── quiz.py
│   │   │   └── teacher.py
│   │   ├── schemas/
│   │   ├── api/v1/
│   │   │   ├── auth.py
│   │   │   ├── feed.py
│   │   │   ├── articles.py
│   │   │   ├── quiz.py
│   │   │   ├── users.py
│   │   │   └── teacher.py
│   │   ├── services/
│   │   │   ├── llm_service.py      # Claude + OpenAI, JSON modu
│   │   │   ├── cache_service.py    # Redis islemleri
│   │   │   └── recommendation.py  # SQL tabanli feed skoru
│   │   ├── tasks/
│   │   │   ├── arq_app.py          # ARQ worker + schedule tanimi (TEK kaynak)
│   │   │   ├── collect_tasks.py
│   │   │   └── simplify_tasks.py
│   │   └── utils/
│   │       └── text_utils.py
│   ├── alembic/
│   ├── tests/
│   │   ├── test_dedup.py
│   │   ├── test_scoring.py
│   │   └── test_api.py
│   ├── pyproject.toml              # uv + ruff + pytest konfigurasyonu
│   ├── Dockerfile
│   └── .env.example
│
├── agents/
│   ├── collectors/
│   │   ├── news_api.py
│   │   └── twitter_agent.py        # Phase 3
│   ├── processors/
│   │   ├── parser.py               # trafilatura + readability fallback
│   │   ├── classifier.py          # LLM ile konu siniflandirma
│   │   ├── dedup.py               # Redis ZADD/ZREMRANGEBYSCORE
│   │   └── media.py               # Gorsel WebP'e donustur, R2'ye yukle
│   ├── ai/
│   │   ├── simplifier.py          # Prompt dosyalarindan yukle, JSON output
│   │   └── quiz_generator.py
│   └── prompts/                   # Versiyonlu prompt dosyalari — TEK kaynak
│       ├── simplify_a1_v1.txt
│       ├── simplify_a2_v1.txt
│       ├── simplify_b1_v1.txt
│       ├── simplify_b2_v1.txt
│       ├── simplify_c1_v1.txt
│       ├── quiz_v1.txt
│       └── daily_digest_v1.txt
│
├── mobile/
│   ├── lib/
│   │   ├── main.dart
│   │   ├── app/
│   │   │   ├── router.dart
│   │   │   └── theme.dart
│   │   ├── features/
│   │   │   ├── auth/screens/
│   │   │   │   ├── splash_screen.dart
│   │   │   │   ├── onboarding_screen.dart
│   │   │   │   ├── level_selection_screen.dart
│   │   │   │   ├── interest_selection_screen.dart
│   │   │   │   └── login_screen.dart
│   │   │   ├── feed/
│   │   │   │   ├── screens/home_feed_screen.dart
│   │   │   │   └── widgets/
│   │   │   │       ├── article_card.dart
│   │   │   │       └── level_badge.dart
│   │   │   ├── article/
│   │   │   │   ├── screens/article_detail_screen.dart
│   │   │   │   └── widgets/
│   │   │   │       ├── level_switcher.dart
│   │   │   │       ├── vocabulary_overlay.dart
│   │   │   │       └── tts_controls.dart
│   │   │   ├── quiz/screens/quiz_screen.dart
│   │   │   ├── profile/
│   │   │   └── teacher/
│   │   └── shared/
│   │       ├── constants.dart      # CEFR seviyeleri, renkler, topic listesi
│   │       ├── models/
│   │       ├── services/
│   │       │   ├── api_service.dart
│   │       │   └── auth_service.dart
│   │       └── widgets/
│   └── pubspec.yaml
│
├── infra/
│   ├── docker-compose.yml
│   ├── docker-compose.dev.yml
│   └── .github/workflows/ci.yml
│
└── docs/
    ├── ROADMAP.md
    └── CHANGELOG.md
```

---

## Veritabani Semasi (PostgreSQL)

**Kurallar:**
- Tablo adlari: Ingilizce `snake_case`
- Her tabloda: `id UUID`, `created_at`, `updated_at`
- Soft delete: `deleted_at TIMESTAMPTZ` — SELECT sorgularinda `WHERE deleted_at IS NULL` zorunlu
- Status alanlari: PostgreSQL native ENUM (VARCHAR CHECK degil — ORM bypass riskini onler)
- Skorlar: `NUMERIC(5,4)` — FLOAT kullanma, 0.0–1.0 arasi precision kaybi olur
- Her migration: `alembic revision --autogenerate`

### ENUM Tanimlari

```sql
CREATE TYPE article_status AS ENUM ('pending', 'processing', 'ready', 'failed', 'archived');
CREATE TYPE user_role AS ENUM ('student', 'teacher', 'admin');
CREATE TYPE cefr_level AS ENUM ('A1', 'A2', 'B1', 'B2', 'C1');
CREATE TYPE assignment_status AS ENUM ('pending', 'in_progress', 'completed');
```

### Tablo: users

```sql
CREATE TABLE users (
  id            UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  email         TEXT UNIQUE NOT NULL,
  password_hash TEXT,
  full_name     TEXT,
  avatar_url    TEXT,
  cefr_level    cefr_level NOT NULL DEFAULT 'B1',
  role          user_role NOT NULL DEFAULT 'student',
  streak_days   INT DEFAULT 0,
  last_active   DATE,
  fcm_token     TEXT,
  is_active     BOOL DEFAULT TRUE,
  created_at    TIMESTAMPTZ DEFAULT now(),
  updated_at    TIMESTAMPTZ DEFAULT now(),
  deleted_at    TIMESTAMPTZ
);

CREATE INDEX idx_users_email ON users(email);
```

### Tablo: user_interests

```sql
CREATE TABLE user_interests (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id    UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  topic      TEXT NOT NULL,
  -- Gecerli: technology|science|business|health|sports|entertainment|world|politics
  weight     NUMERIC(3,2) DEFAULT 1.0 CHECK (weight >= 0 AND weight <= 1),
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(user_id, topic)
);

CREATE INDEX idx_user_interests_user ON user_interests(user_id);
```

### Tablo: articles

```sql
CREATE TABLE articles (
  id             UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  source_url     TEXT NOT NULL,
  url_hash       CHAR(64) NOT NULL UNIQUE,  -- SHA256
  title_original TEXT NOT NULL,
  body_original  TEXT NOT NULL,
  summary        TEXT,
  topic          TEXT,
  source_name    TEXT,
  published_at   TIMESTAMPTZ,
  image_url      TEXT,           -- CDN URL; islendikten sonra doldurulur
  status         article_status DEFAULT 'pending',
  language       CHAR(2) DEFAULT 'en',
  word_count_orig INT,
  created_at     TIMESTAMPTZ DEFAULT now(),
  updated_at     TIMESTAMPTZ DEFAULT now(),
  deleted_at     TIMESTAMPTZ
);

CREATE INDEX idx_articles_url_hash ON articles(url_hash);
CREATE INDEX idx_articles_topic ON articles(topic);
CREATE INDEX idx_articles_status ON articles(status);
CREATE INDEX idx_articles_published ON articles(published_at DESC);
```

### Tablo: article_scores

Skorlar articles tablosundan ayri — denormalizasyonu onler, bagimsiz guncellenir.

```sql
CREATE TABLE article_scores (
  article_id             UUID PRIMARY KEY REFERENCES articles(id) ON DELETE CASCADE,
  twitter_trend_score    NUMERIC(5,4) DEFAULT 0,
  news_popularity_score  NUMERIC(5,4) DEFAULT 0,
  teacher_priority_score NUMERIC(5,4) DEFAULT 0,
  global_score           NUMERIC(5,4) DEFAULT 0,
  recalculated_at        TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_article_scores_global ON article_scores(global_score DESC);
```

Global skor formulu (uygulama katmaninda hesaplanir, saatlik guncellenir):
```
global_score = 0.4 * twitter_trend + 0.3 * news_popularity + 0.3 * teacher_priority
```

### Tablo: article_versions

```sql
CREATE TABLE article_versions (
  id               UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  article_id       UUID REFERENCES articles(id) ON DELETE CASCADE NOT NULL,
  cefr_level       cefr_level NOT NULL,
  title_simplified TEXT NOT NULL,
  body_simplified  TEXT NOT NULL,
  word_count       INT,
  llm_model_used   TEXT,
  prompt_version   TEXT DEFAULT 'v1',
  prompt_hash      CHAR(64),       -- Kullanilan promptun SHA256'si — A/B test icin
  created_at       TIMESTAMPTZ DEFAULT now(),
  updated_at       TIMESTAMPTZ DEFAULT now(),
  UNIQUE(article_id, cefr_level)
);

CREATE INDEX idx_article_versions_article ON article_versions(article_id);
```

### Tablo: vocabulary

```sql
CREATE TABLE vocabulary (
  id               UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  word             TEXT NOT NULL,
  cefr_level       cefr_level NOT NULL,
  definition       TEXT NOT NULL,
  example_sentence TEXT,
  turkish_meaning  TEXT,
  created_at       TIMESTAMPTZ DEFAULT now(),
  UNIQUE(word, cefr_level)
);
```

### Tablo: user_reading_history

UNIQUE kaldirildi — kullanici ayni makaleyi farkli seviyelerde yeniden okuyabilir.

```sql
CREATE TABLE user_reading_history (
  id                UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  user_id           UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  article_id        UUID REFERENCES articles(id) ON DELETE CASCADE NOT NULL,
  cefr_level_read   cefr_level NOT NULL,
  read_duration_sec INT DEFAULT 0,
  read_percentage   NUMERIC(5,2) DEFAULT 0 CHECK (read_percentage >= 0 AND read_percentage <= 100),
  completed         BOOL DEFAULT FALSE,
  quiz_score        NUMERIC(5,2),     -- NULL: quiz cozulmemis
  is_favorite       BOOL DEFAULT FALSE,
  is_reread         BOOL DEFAULT FALSE,
  last_read_at      TIMESTAMPTZ DEFAULT now(),
  created_at        TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_reading_user ON user_reading_history(user_id);
CREATE INDEX idx_reading_favorites ON user_reading_history(user_id, is_favorite) WHERE is_favorite = TRUE;
```

`user_favorites` tablosu yok — `is_favorite` kolonu kullanilir.

### Tablo: quizzes

```sql
CREATE TABLE quizzes (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  article_id UUID REFERENCES articles(id) ON DELETE CASCADE NOT NULL,
  cefr_level cefr_level NOT NULL,
  questions  JSONB NOT NULL,
  created_at TIMESTAMPTZ DEFAULT now(),
  UNIQUE(article_id, cefr_level)
);
```

Quiz JSONB yapisi:
```json
[
  {
    "id": "q1",
    "type": "multiple_choice",
    "question": "What is the main topic of the article?",
    "options": ["Climate change", "Technology", "Sports", "Politics"],
    "correct_answer": 0,
    "explanation": "The article discusses..."
  }
]
```

### Tablo: teacher_assignments

```sql
CREATE TABLE assignments (
  id         UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  teacher_id UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  article_id UUID REFERENCES articles(id) ON DELETE CASCADE NOT NULL,
  class_name TEXT,
  due_date   DATE,
  note       TEXT,
  created_at TIMESTAMPTZ DEFAULT now()
);

CREATE INDEX idx_assignments_teacher ON assignments(teacher_id);
```

### Tablo: assignment_submissions

```sql
CREATE TABLE assignment_submissions (
  id            UUID DEFAULT gen_random_uuid() PRIMARY KEY,
  assignment_id UUID REFERENCES assignments(id) ON DELETE CASCADE NOT NULL,
  student_id    UUID REFERENCES users(id) ON DELETE CASCADE NOT NULL,
  status        assignment_status DEFAULT 'pending',
  completed_at  TIMESTAMPTZ,
  created_at    TIMESTAMPTZ DEFAULT now(),
  UNIQUE(assignment_id, student_id)
);
-- Quiz skoru icin user_reading_history sorgula: WHERE user_id = student_id AND article_id = assignment.article_id
```

---

## Redis Anahtar Yapisi

```
# Makale icerigi (15 dk TTL)
article:{article_id}:level:{cefr_level}  → JSON

# Kullanici feed (5 dk TTL, cursor tabanli)
user:{user_id}:feed:{cursor_hash}  → JSON

# Kelime sozlugu (1 saat TTL)
vocab:{word}:{cefr_level}  → JSON

# Rate limiting (sliding window, sorted set)
ratelimit:{user_id}:{endpoint}  → ZSET (timestamp → count)

# Son 24 saatin baslik listesi (tekrar onleme, sorted set)
recent_titles  → ZSET (title → unix_timestamp)
```

---

## Ajan Mimarisi

### Prompt Versiyonlama (Kural)

Promptlar `agents/prompts/` klasoründe `.txt` dosyasi olarak saklanir. **Hicbir prompt Python koduna hardcode edilmez.**

```python
# agents/ai/simplifier.py
import pathlib, hashlib

def load_prompt(name: str, version: str = "v1") -> str:
    path = pathlib.Path(f"agents/prompts/{name}_{version}.txt")
    return path.read_text(encoding="utf-8")

def prompt_hash(prompt: str) -> str:
    return hashlib.sha256(prompt.encode()).hexdigest()
```

Prompt degistirilecekse: yeni dosya olustur (v2), eski dosyaya dokunma.
`article_versions.prompt_hash` hangi promptun kullanildigini izler → A/B test mumkun.

### 1. Kaynak Ajanlar — `agents/collectors/news_api.py`

```python
async def collect_from_newsapi(category: str, page_size: int = 20):
    params = {"category": category, "language": "en",
              "pageSize": page_size, "apiKey": settings.NEWSAPI_KEY}
    response = await httpx_client.get("https://newsapi.org/v2/top-headlines", params=params)

    for item in response.json().get("articles", []):
        url_hash = sha256(item["url"].encode()).hexdigest()
        exists = await db.scalar(select(func.count()).where(Article.url_hash == url_hash))
        if not exists:
            article = Article(source_url=item["url"], url_hash=url_hash,
                              title_original=item["title"],
                              body_original=item.get("content", ""),
                              source_name=item["source"]["name"],
                              published_at=parse_datetime(item["publishedAt"]))
            db.add(article)
    await db.commit()
```

**Twitter Ajani (Phase 3):** Tweet'ten URL cek → ayni pipeline'a sok, `teacher_priority_score=0`.
**Ogretmen Ajani:** `POST /teacher/articles` → `teacher_priority_score=1.0` ile ekle.

### 2. Icerik Cekici — `agents/processors/parser.py`

```python
import trafilatura

async def extract_full_content(url: str) -> dict:
    downloaded = trafilatura.fetch_url(url)
    text = trafilatura.extract(downloaded, include_comments=False,
                               include_tables=False, no_fallback=False)
    if text:
        meta = trafilatura.extract_metadata(downloaded)
        return {"title": meta.title, "body": text,
                "publish_date": meta.date, "top_image": meta.image}
    return await extract_with_readability(url)  # fallback
```

### 3. Dil Sadelestirme — `agents/ai/simplifier.py`

**KRITIK:** Her haber icin 5 ayrı LLM cagrisi yapmak yerine **lazy generation** kullan:
- Kullanicinin mevcut seviyesi Phase 1'de hemen uretilir
- Diger seviyeler ilk talep aninda uretilip cache'lenir (on-demand)
- Bu sekilde LLM maliyeti 5x'ten ortalama 1.5x'e duser

**Cikti formati:** Prompt'ta JSON ciktisi iste — string parsing kullanma.

Prompt sonu ornegi (`agents/prompts/simplify_a1_v1.txt` icinde):
```
...Write the A1 version now.
Respond with valid JSON only:
{"title": "...", "body": "..."}
No explanations, no markdown, only JSON.
```

```python
async def simplify_to_level(article: Article, level: str, version: str = "v1") -> dict:
    prompt_text = load_prompt(f"simplify_{level.lower()}", version)
    filled = prompt_text.replace("{article_text}", article.body_original)
    p_hash = prompt_hash(prompt_text)

    result_json = await llm_service.complete_json(filled)  # JSON modu
    # result_json garantili: {"title": "...", "body": "..."}

    await save_article_version(
        article_id=article.id, level=level,
        title=result_json["title"], body=result_json["body"],
        prompt_version=version, prompt_hash=p_hash
    )
```

#### CEFR Seviyeleri — Referans

| Seviye | Kelime Haznesi | Maks Cumle | Yapilar |
|--------|----------------|------------|---------|
| A1 | ~500 en yaygin | 8 kelime | Simdiki/gecmis, basit |
| A2 | ~1000 | 12 kelime | Basit baglaclar |
| B1 | ~3000 | 18 kelime | Modal fiiller, basit pasif |
| B2 | ~5000 | 25 kelime | Karmasik yapilar |
| C1 | Tam | 30+ | Akademik, idiomatic |

### 4. Puanlama — `backend/app/services/recommendation.py`

Feed skoru **SQL'de hesaplanir**, Python loop'u yok.

```sql
-- Kullanici feed sorgusu (cursor tabanli)
SELECT
  a.id, a.title_original, a.topic, a.image_url, a.published_at,
  av.title_simplified, av.body_simplified,
  s.global_score * 0.6 +
    COALESCE(ui.weight, 0.1) * 0.4 AS feed_score
FROM articles a
JOIN article_versions av  ON av.article_id = a.id AND av.cefr_level = :user_level
JOIN article_scores s     ON s.article_id = a.id
LEFT JOIN user_interests ui
  ON ui.user_id = :user_id AND ui.topic = a.topic
LEFT JOIN user_reading_history h
  ON h.user_id = :user_id AND h.article_id = a.id
WHERE a.status = 'ready'
  AND a.deleted_at IS NULL
  AND a.published_at > now() - interval '72 hours'
  AND (h.id IS NULL OR h.last_read_at < now() - interval '24 hours')
  AND (:cursor_score IS NULL OR s.global_score < :cursor_score)
ORDER BY feed_score DESC
LIMIT :page_size;
```

`feed_score` onceden hesaplanip `article_scores`'a yazilmaz; her sorguda hesaplanir (PostgreSQL icin O(n) degil, index ile verimli).

### 5. Tekillik Denetimi — `agents/processors/dedup.py`

Redis sorted set kullan — liste degil. EXPIRE list'e her eklediginde sifirlanir, sorted set'te otomatik temizleme yapilir.

```python
import time

async def is_duplicate(url: str, title: str) -> bool:
    # 1. URL hash (kesin eslesme)
    url_hash = sha256(url.encode()).hexdigest()
    if await db.scalar(select(func.count()).where(Article.url_hash == url_hash)):
        return True

    # 2. Baslik benzerligi — sorted set ile 24 saat penceresi
    now = time.time()
    cutoff = now - 86400  # 24 saat oncesi

    await redis.zremrangebyscore("recent_titles", "-inf", cutoff)  # Eski kayitlari sil
    recent = await redis.zrange("recent_titles", 0, -1)

    if recent:
        similarity = max(compute_similarity(title, t.decode()) for t in recent)
        if similarity > 0.85:
            return True

    await redis.zadd("recent_titles", {title: now})
    return False
```

### 6. Medya Ajani — `agents/processors/media.py`

```python
async def process_article_image(article_id: str, raw_image_url: str):
    image_bytes = await download_image(raw_image_url)
    processed = await resize_and_convert(image_bytes, width=800, height=450)  # 16:9 WebP
    cdn_url = await upload_to_r2(
        key=f"articles/{article_id}/cover.webp",
        data=processed, content_type="image/webp"
    )
    await db.execute(
        update(Article).where(Article.id == article_id)
        .values(image_url=cdn_url)
    )
```

---

## ARQ — Asenkron Gorev Kuyrugu

Celery yerine ARQ kullanilir. FastAPI async ile native uyumlu.

**`backend/app/tasks/arq_app.py`** — Tum gorev tanimlari tek dosyada.

```python
from arq import cron

# Gorev fonksiyonlari
async def collect_newsapi(ctx):
    from agents.collectors.news_api import collect_all_categories
    await collect_all_categories()

async def refresh_scores(ctx):
    from backend.app.services.recommendation import refresh_global_scores
    await refresh_global_scores()

async def archive_old_articles(ctx):
    await db.execute(
        update(Article)
        .where(Article.published_at < now() - interval("7 days"))
        .values(status="archived")
    )

# ARQ WorkerSettings
class WorkerSettings:
    functions = [collect_newsapi, refresh_scores, archive_old_articles]
    cron_jobs = [
        cron(collect_newsapi, hour=None, minute={0, 10, 20, 30, 40, 50}),  # 10 dk
        cron(refresh_scores, hour=None, minute=0),                          # Saatlik
        cron(archive_old_articles, hour=2, minute=0),                       # Gece 02:00
    ]
    redis_settings = RedisSettings.from_dsn(settings.REDIS_URL)
    max_jobs = 20
    job_timeout = 300  # 5 dakika
```

Docker Compose'da worker servisi:
```yaml
arq-worker:
  build: ./backend
  command: arq app.tasks.arq_app.WorkerSettings
  env_file: .env
  depends_on:
    - db
    - redis
```

---

## LLM Servisi — `backend/app/services/llm_service.py`

JSON modu kullan — string parsing yapma.

```python
import json
from anthropic import AsyncAnthropic
from openai import AsyncOpenAI

class LLMService:
    def __init__(self):
        self.claude = AsyncAnthropic(api_key=settings.ANTHROPIC_API_KEY)
        self.openai = AsyncOpenAI(api_key=settings.OPENAI_API_KEY)

    async def complete_json(self, prompt: str, max_tokens: int = 1500) -> dict:
        """JSON ciktisi garanti edilir — parse hatasi olmaz."""
        try:
            response = await self.claude.messages.create(
                model=settings.ANTHROPIC_MODEL,
                max_tokens=max_tokens,
                messages=[{"role": "user", "content": prompt}]
            )
            return json.loads(response.content[0].text)
        except Exception as e:
            logger.warning(f"Claude failed: {e}, falling back to OpenAI")
            response = await self.openai.chat.completions.create(
                model="gpt-4o-mini",
                response_format={"type": "json_object"},
                messages=[{"role": "user", "content": prompt}],
                max_tokens=max_tokens
            )
            return json.loads(response.choices[0].message.content)
```

---

## Makale Isleme Akisi (End-to-End)

```
1. ARQ cron → collect_newsapi() → 10 dk aralikli
2. Her URL icin:
   a. is_duplicate(url, title)? → Evet: atla
   b. Article olustur (status='pending')
   c. ARQ kuyruğuna is: extract_content(article_id)

3. extract_content gorevi:
   a. trafilatura ile tam metin cek
   b. classify_topic → Claude (JSON: {"topic": "science"})
   c. status = 'processing'
   d. ARQ: simplify_article(article_id, user_level) — lazy, tek seviye
   e. ARQ: process_image(article_id, image_url)

4. simplify_article gorevi:
   a. load_prompt() dosyadan yukle, hash hesapla
   b. Claude API → JSON ciktisi {"title": "...", "body": "..."}
   c. ArticleVersion kaydet (prompt_hash ile)
   d. Ilk seviye tamam → status = 'ready'
   e. Diger seviyeler on-demand (kullanici isteyince)

5. refresh_scores gorevi (saatlik):
   a. article_scores guncelle
   b. Etkilenen kullanici feed cache'lerini invalidate et
```

---

## API Endpoint Tasarimi

**Base URL:** `https://api.ailevel.news/api/v1`
**Auth:** `Authorization: Bearer <access_token>` (JWT, PyJWT ile)

### Auth
```
POST /auth/register
POST /auth/login       → {access_token, refresh_token}
POST /auth/refresh
POST /auth/logout
POST /auth/forgot-password
POST /auth/reset-password
GET  /auth/me
```

### Feed (cursor tabanli pagination)
```
GET /feed?level=B1&topic=science&cursor=<opak_token>&limit=20
GET /feed/trending
GET /feed/fresh
```

Feed response:
```json
{
  "items": [
    {
      "id": "uuid",
      "title": "Scientists Find New Species",
      "topic": "science",
      "image_url": "https://cdn.ailevel.news/...",
      "published_at": "2026-04-02T10:30:00Z",
      "source_name": "BBC News",
      "available_levels": ["A1", "B1", "C1"],
      "reading_time_min": 3,
      "is_read": false,
      "is_favorite": false
    }
  ],
  "next_cursor": "eyJzY29yZSI6MC44N30"
}
```

Cursor: `base64({"score": 0.87, "id": "uuid"})` — offset yok, O(1) scroll.

### Makaleler
```
GET    /articles/{id}?level=B1
GET    /articles/{id}/compare?levels=A1,B1,C1
GET    /articles/{id}/quiz
POST   /articles/{id}/quiz/submit   body: {"answers": [0, 2, 1, 3, 0]}
POST   /articles/{id}/read          body: {"level":"B1","read_pct":75,"duration_sec":180}
POST   /articles/{id}/favorite      → is_favorite = true
DELETE /articles/{id}/favorite      → is_favorite = false
GET    /articles/{id}/vocab?level=B1
```

Makale response:
```json
{
  "id": "uuid",
  "content": {"level": "B1", "title": "...", "body": "...", "word_count": 312},
  "topic": "science",
  "image_url": "...",
  "source_url": "...",
  "source_name": "BBC News",
  "published_at": "...",
  "available_levels": ["A1", "A2", "B1"],
  "reading_time_min": 3
}
```

### Kelime
```
GET    /vocab/lookup?word=resilient&level=B1
GET    /vocab/saved
POST   /vocab/save    body: {"word": "resilient", "level": "B1"}
DELETE /vocab/{word}
```

### Kullanici
```
GET /users/me/profile
PUT /users/me/profile
PUT /users/me/level
GET /users/me/interests
PUT /users/me/interests
GET /users/me/progress
GET /users/me/favorites
GET /users/me/history
GET /users/me/streak
```

### Ogretmen
```
POST /teacher/articles
GET  /teacher/assignments
POST /teacher/assignments
GET  /teacher/assignments/{id}/results
GET  /teacher/students
```

---

## Flutter Mobil Uygulama

### Tema — `mobile/lib/app/theme.dart`

```dart
class AppTheme {
  static const Color primary       = Color(0xFF6C63FF);
  static const Color secondary     = Color(0xFF00C9A7);
  static const Color background    = Color(0xFF0F0F1A);
  static const Color surface       = Color(0xFF1A1A2E);
  static const Color surfaceVariant= Color(0xFF252542);
  static const Color onSurface     = Color(0xFFE8E8F0);
  static const Color textSecondary = Color(0xFF8888AA);

  static const Map<String, Color> levelColors = {
    'A1': Color(0xFF4CAF50),  // Yesil
    'A2': Color(0xFF8BC34A),
    'B1': Color(0xFF03A9F4),  // Mavi
    'B2': Color(0xFF9C27B0),
    'C1': Color(0xFFFF5722),  // Turuncu
  };
}
```

Font: `Inter` (Google Fonts). Material 3.

### Ekranlar

**Splash + Onboarding:** 3 sayfalik PageView → seviye secimi → ilgi alani secimi → kayit.
En az 2 ilgi alani secimi zorunlu.

**Ana Feed:**
```
[Profil]  AI Level News  [Bildirim]
[All] [Tech] [Science] [...]         ← yatay filtre
ArticleCard (gorsel 16:9, topic chip, level badge, favori ikon)
...infinite scroll (cursor tabanli)
[Feed] [Favori] [Quiz] [Profil]      ← alt nav
```

**Makale Detay:**
```
[Geri] [Paylas] [Favori] [TTS]
[Kapak Gorsel]
Konu | Kaynak | Tarih
BASLIK
[A1] [A2] [B1] [B2] [C1]  ← level switcher (fade transition)
Makale metni (kelimeye uzun basinca vocab overlay)
[Quiz Coz] [Seviyeleri Karsilastir]
```

- **Vocabulary Overlay:** kelime + CEFR rozeti + Ingilizce tanim + ornek + Turkce + "Save" butonu
- **TTS:** Oynat/Dur/Devam, hiz 0.75x–1.5x, aktif cumle vurgulanir
- **Level Switcher:** hazir olmayan seviye = soluk + spinner; hazir olunca fade ile gelir

**Quiz:** Progress bar, 4 secenek, dogru/yanlis animasyon, son ekranda skor + yanlislar ozeti.

**Profil:** Streak, toplam makale, kelime, okuma suresi; seviye dagilimi grafigi; favoriler, gecmis, kaydedilen kelimeler.

**Seviye Karsilastirma:** 2 sutun yan yana, synchronized scroll, altta kelime sayisi karsilastirmasi.

### Flutter Hata Yonetimi

```dart
final feedProvider = FutureProvider<List<Article>>((ref) async {
  try {
    return await ref.read(apiServiceProvider).getFeed();
  } on DioException catch (e) {
    if (e.response?.statusCode == 401) {
      await ref.read(authServiceProvider).refreshToken();
      return ref.read(apiServiceProvider).getFeed();
    }
    throw AppException(message: 'Haberler yuklenemedi. Tekrar deneyin.');
  }
});
```

---

## Versiyonlama

```
0.1.0 → MVP (NewsAPI + A1/B1 + temel feed + auth)
0.2.0 → Smart Feed (kisisellesme + tum seviyeler + scoring)
0.3.0 → Agent System (Twitter + dedup + scheduler)
0.4.0 → Learning Features (vocab + quiz + progress)
1.0.0 → Premium (TTS + daily digest + offline + teacher)
```

`docs/CHANGELOG.md` formati:
```markdown
## [0.2.0] - 2026-04-15
### Added
- NewsAPI entegrasyonu
- A1 simplification agent
### Fixed
- duplicate detection bug
```

---

## Branch Stratejisi

```
main      → production
develop   → aktif gelistirme
feature/* → yeni ozellik (feature/news-agent)
fix/*     → bug fix (fix/dedup-ttl)
```

---

## Test Stratejisi

Oncelik sirasi:
1. `agents/processors/dedup.py` — ilk yaz, kritik
2. `backend/app/services/recommendation.py` — feed skoru
3. `agents/processors/parser.py` — icerik cekme
4. API integration testleri

```bash
uv run pytest backend/tests/ -v
uv run ruff check .
uv run ruff format .
```

---

## MVP Faz Plani

### Phase 1 — MVP, v0.1.0

- [ ] DB seması + Alembic migration
- [ ] FastAPI (auth + feed + articles)
- [ ] `agents/collectors/news_api.py`
- [ ] `agents/processors/parser.py` (trafilatura)
- [ ] `agents/processors/dedup.py` (sorted set)
- [ ] `agents/ai/simplifier.py` (A1 + B1 + lazy)
- [ ] ARQ worker + cron
- [ ] Docker Compose
- [ ] Flutter: onboarding + feed + detay

**Basari kriteri:** Kullanici kayit olur, gercek haberleri A1/B1'de okuyabilir.

### Phase 2 — Smart Feed, v0.2.0
- [ ] Tum CEFR seviyeleri (A2/B2/C1)
- [ ] SQL tabanli feed skoru
- [ ] Kisisellestirilmis feed
- [ ] Redis cursor cache
- [ ] Gorsel CDN (R2)

### Phase 3 — Agent System, v0.3.0
- [ ] Twitter/X ajani
- [ ] Ogretmen girisi + teacher_priority_score
- [ ] Tam ARQ schedule

### Phase 4 — Learning, v0.4.0
- [ ] Vocabulary overlay + kaydetme
- [ ] Quiz uretici + ekrani
- [ ] Okuma gecmisi + streak
- [ ] Ilerleme dashboard'u
- [ ] Seviye karsilastirma

### Phase 5 — Premium, v1.0.0
- [ ] TTS entegrasyonu
- [ ] Gunluk Digest (push + FCM)
- [ ] Offline mod (Isar cache)
- [ ] Ogretmen Modu (atama + takip)
- [ ] OpenTelemetry (Jaeger/OTLP)
- [ ] App Store + Google Play

---

## Guvenlik

- `PyJWT>=2.8` kullan, `python-jose` yasak
- JWT: Access 15 dk, Refresh 30 gun, secret 64+ karakter
- API anahtarlari `.env`'de, koda yazilmaz, Git'e gitmez
- CORS: sadece `settings.ALLOWED_ORIGINS`
- Rate limiting: ARQ worker seviyesinde + FastAPI middleware
- Rate limit Redis pattern (atomic, sliding window):
  ```python
  now = time.time()
  key = f"ratelimit:{user_id}:{endpoint}"
  await redis.zremrangebyscore(key, 0, now - 60)
  count = await redis.zcard(key)
  if count >= 30:
      raise HTTPException(status_code=429)
  await redis.zadd(key, {str(now): now})
  await redis.expire(key, 61)
  ```
- SQLAlchemy parametreli sorgu — raw SQL yazma
- Pydantic v2 ile tum input validate edilir
- Soft delete: `WHERE deleted_at IS NULL` tum SELECT'lerde zorunlu
- Claude API anahtari backend'de kalir, Flutter'a gitmez

---

## Ortam Degiskenleri — `.env.example`

```bash
DATABASE_URL=postgresql+asyncpg://user:pass@localhost:5432/ailevel_news
REDIS_URL=redis://localhost:6379/0

ANTHROPIC_API_KEY=sk-ant-...
OPENAI_API_KEY=sk-...
ANTHROPIC_MODEL=claude-3-5-sonnet-20241022

NEWSAPI_KEY=...
TWITTER_BEARER_TOKEN=...

CLOUDFLARE_R2_ACCOUNT_ID=...
CLOUDFLARE_R2_ACCESS_KEY=...
CLOUDFLARE_R2_SECRET_KEY=...
CLOUDFLARE_R2_BUCKET=ailevel-news-media
CDN_BASE_URL=https://cdn.ailevel.news

JWT_SECRET=...  # 64+ karakter
JWT_ALGORITHM=HS256
ACCESS_TOKEN_EXPIRE_MINUTES=15
REFRESH_TOKEN_EXPIRE_DAYS=30

ENVIRONMENT=development
DEBUG=true
ALLOWED_ORIGINS=http://localhost:3000,https://ailevel.news
```

---

## Docker Compose

```yaml
services:
  api:
    build: ./backend
    ports: ["8000:8000"]
    env_file: .env
    depends_on: [db, redis]

  arq-worker:
    build: ./backend
    command: arq app.tasks.arq_app.WorkerSettings
    env_file: .env
    depends_on: [db, redis]

  db:
    image: postgres:15-alpine
    volumes: [postgres_data:/var/lib/postgresql/data]
    environment:
      POSTGRES_DB: ailevel_news
      POSTGRES_USER: ${POSTGRES_USER}
      POSTGRES_PASSWORD: ${POSTGRES_PASSWORD}

  redis:
    image: redis:7-alpine
    volumes: [redis_data:/data]

volumes:
  postgres_data:
  redis_data:
```

---

## Onemli Uyarilar

**ASLA yapma:**
- `python-jose` kullanma — `PyJWT` kullan
- `newspaper3k` kullanma — `trafilatura` kullan
- `Hive` kullanma Flutter'da — `Isar` kullan
- Celery async task yazma — `ARQ` kullan
- Prompt'u Python koduna hardcode etme — `agents/prompts/*.txt`'ten yukle
- Mevcut prompt dosyasini degistirme — yeni versiyon olustur (v2, v3...)
- LLM ciktisini string parse etme — JSON modu kullan
- `FLOAT` tip kullanma skorlar icin — `NUMERIC(5,4)` kullan
- `agents/scheduler/` altinda baskara schedule tanimlama — tek kaynak: `arq_app.py`
- `user_favorites` tablosu olusturma — `user_reading_history.is_favorite` kullan
- Offset pagination (`?page=1`) — cursor tabanli kullan
- `deleted_at` olan kayitlari sorgularda dahil etme
- `pip` kullanma — `uv` kullan
- `.env` dosyasini Git'e commit etme

**Her zaman yap:**
- Yeni tablo: `alembic revision --autogenerate`
- LLM sonucunu Redis'te cache'le (ayni haber + seviye kombinasyonu tekrar islenmez)
- Kullanici okuma verisini detayli logla (seviye, sure, yuzde, vocab tiklamalari) — ML icin
- `dedup.py`'i Phase 1'de kur — Twitter + NewsAPI ayni haberi 5 kaynaktan getirebilir
- CEFR degerlerini her zaman ENUM ile dogrula
- Feed sorgusuna `WHERE deleted_at IS NULL` ekle
- ARQ task'larinda `try/except` + `ctx["redis"]` ile retry mekanizmasi
- HTTP cache header ekle (ETag + Cache-Control: max-age=300) feed endpoint'ine
- Her feature icin branch ac: `feature/xxx`
- `docs/CHANGELOG.md`'yi her release oncesi guncelle

**Kod stili:**
- Python: `ruff check --fix . && ruff format .` (Black + isort yerine)
- Dart: `flutter analyze` sifir hata, `const` constructor zorunlu
- Sabitler: `shared/constants.py` (backend) + `mobile/lib/shared/constants.dart` (Flutter)
- Fonksiyon max 40 satir — uzun fonksiyonu parcala
- `print` / `logger.debug` uretimde birakilmaz

**Data stratejisi (ML icin zemin):**
- Her kelime tiklamasini logla: `word`, `article_id`, `user_id`, `cefr_level`
- Her okuma seansini kaydet: sure, yuzde, seviye
- Quiz sonuclari: hangi soru yanlis, hangi kelime bilinmiyor
- Bu veri Phase 5+ icin ML / adaptif ogrenme altyapisinin temelidir

---

*Son guncelleme: Nisan 2026*
