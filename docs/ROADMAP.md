# AI Level News — Roadmap

## Vision

A personalized, AI-native English news learning platform.
Users read real news adapted to their CEFR level (A1–C1), learn vocabulary in context, and track progress.

---

## Phase 1 — MVP `v0.1.0`

**Goal:** User signs up, reads real news at A1/B1, can navigate feed.

- [x] Project architecture (CLAUDE.md)
- [x] Backend skeleton (FastAPI + ARQ + PostgreSQL + Redis)
- [x] Agents skeleton (collectors + processors + AI)
- [x] Flutter mobile skeleton
- [ ] DB schema finalized + Alembic migration
- [ ] NewsAPI integration live
- [ ] A1 + B1 simplification end-to-end
- [ ] Auth (register/login/JWT)
- [ ] Feed endpoint with cursor pagination
- [ ] Article detail with level switcher
- [ ] Docker Compose working locally

**Success criterion:** A real user can register, see today's headlines simplified to their level, and read one article.

---

## Phase 2 — Smart Feed `v0.2.0`

- [ ] All 5 CEFR levels (A2/B2/C1) on-demand
- [ ] SQL feed scoring (interest weight + global score)
- [ ] Personalized feed per user
- [ ] Redis cursor cache (5 min TTL)
- [ ] Image CDN via Cloudflare R2
- [ ] Vocabulary lookup endpoint

---

## Phase 3 — Agent System `v0.3.0`

- [ ] Twitter/X news collector
- [ ] Teacher article submission
- [ ] `teacher_priority_score` pipeline
- [ ] Full ARQ schedule (10 min collect, hourly score refresh)
- [ ] OpenTelemetry distributed tracing

---

## Phase 4 — Learning Features `v0.4.0`

- [ ] Vocabulary overlay (tap-to-lookup)
- [ ] Save vocabulary
- [ ] Quiz screen (5 questions, explanation)
- [ ] Reading history + streak
- [ ] Progress dashboard
- [ ] Level comparison screen (2-column synchronized scroll)

---

## Phase 5 — Premium `v1.0.0`

- [ ] TTS with active sentence highlight
- [ ] Daily Digest push notification (FCM)
- [ ] Offline mode (Isar local cache)
- [ ] Teacher mode (assign articles, track students)
- [ ] App Store + Google Play submission
- [ ] Adaptive level recommendation (ML)
