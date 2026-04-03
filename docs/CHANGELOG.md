# Changelog

All notable changes to AI Level News are documented here.

Format: [Keep a Changelog](https://keepachangelog.com/en/1.0.0/)
Versioning: [Semantic Versioning](https://semver.org/spec/v2.0.0.html)

---

## [Unreleased]

### Added
- Project skeleton: backend, agents, mobile, infra directories
- CLAUDE.md architecture document
- FastAPI backend with auth, feed, articles, quiz endpoints
- SQLAlchemy 2.0 async models with Alembic migrations
- ARQ async task queue with cron schedule
- NewsAPI collector agent
- trafilatura-based content parser with readability fallback
- Redis sorted-set deduplication agent
- LLM simplifier agent with prompt versioning (A1–C1)
- Quiz generator agent
- Flutter mobile app skeleton with Riverpod + GoRouter
- Docker Compose production and dev configurations
- GitHub Actions CI pipeline

---

## [0.1.0] - TBD

### Added
- MVP release: user registration/login, real news at A1/B1 levels
- Cursor-based personalized feed
- Article detail with level switcher
- Basic quiz functionality
- Learning streak tracking
