# Content Recommendation Bot

A Telegram bot that recommends content based on each user's ratings and tag preferences, with one scoring
algorithm that learns per-user weights.

---

## Overview

This project demonstrates a production-ready Telegram bot architecture with:

- **Personalized Recommendations**: selectable scoring algorithms, including an adaptive ranker that learns
  per-user weights from the user's ratings
- **Tag Preferences**: users can follow tags, ban them or mark them sensitive
- **Multi-Language Support**: English, Russian, Spanish, French, German
- **Ports & Adapters**: the scoring path depends on interfaces, so tests run it against mocks
- **Production Infrastructure**: Docker, PostgreSQL, Redis, Prometheus, Grafana, Loki

---

## Architecture Highlights

### Hexagonal Architecture

The core path, which scores posts and delivers them, uses a **Hexagonal Architecture** (Ports and Adapters).
Other handlers still call the database module directly.

```
┌─────────────────────────────────────────────────────────────────┐
│                        Telegram Bot                             │
│                     (Presentation Layer)                        │
└───────────────────────────┬─────────────────────────────────────┘
                            │
┌───────────────────────────▼─────────────────────────────────────┐
│                     Application Layer                           │
│        (ScoringService, tag blocklist service)                  │
└───────────────────────────┬─────────────────────────────────────┘
                            │
        ┌───────────────────┼───────────────────┐
        │                   │                   │
┌───────▼───────┐   ┌───────▼───────┐   ┌───────▼───────┐
│ Domain Layer  │   │ Domain Layer  │   │ Domain Layer  │
│   (Scoring,   │   │  (Blocklist   │   │ (Validators)  │
│    filters)   │   │   matcher)    │   │               │
└───────────────┘   └───────────────┘   └───────────────┘

┌─────────────────────────────────────────────────────────────────┐
│                    Infrastructure Layer                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────┐              │
│  │ Interfaces  │  │   API       │  │  Database   │              │
│  │ (Ports)     │  │ (Adapters)  │  │ (Adapters)  │              │
│  └─────────────┘  └─────────────┘  └─────────────┘              │
└─────────────────────────────────────────────────────────────────┘
```

**Key Benefits:**
- Scoring, filtering and validation rules kept apart from Telegram and database code
- Testability via dependency injection
- Swappable implementations: real adapters in production, in-memory mocks in tests

See [Architecture Documentation](docs/ARCHITECTURE.md) for detailed diagrams.

---

## Tech Stack

| Component | Technology |
|-----------|------------|
| **Language** | Python 3.13 |
| **Framework** | python-telegram-bot 22.4 |
| **Database** | PostgreSQL 15 (SQLAlchemy 2.0 + SQLModel) |
| **Migrations** | Alembic |
| **Cache** | Redis 7 |
| **Testing** | pytest, pytest-asyncio, pytest-cov |
| **CI/CD** | GitHub Actions |
| **Containerization** | Docker, Docker Compose |
| **Monitoring** | Prometheus + Grafana, Loki + Promtail for logs |

---

## Project Structure

```
project/
├── main/                      # Source code
│   ├── telegram_bot/          # Bot conversation handlers
│   ├── user/handlers/         # Session, settings and onboarding logic
│   ├── application/           # Service orchestration layer
│   ├── domain/                # Business logic
│   │   ├── scoring/           # Recommendation algorithms
│   │   └── handlers/          # Filter builders, validators
│   ├── infrastructure/        # External I/O adapters
│   │   ├── interfaces/        # Abstract interfaces (ports)
│   │   ├── api/               # External API implementations
│   │   ├── database/          # PostgreSQL repositories
│   │   └── mocks/             # Mock implementations for testing
│   └── langs/                 # Multi-language support
├── db/                        # Database models and repositories
│   ├── models.py              # SQLModel ORM models
│   └── repositories/          # Repository pattern
├── alembic/                   # Alembic migrations
├── tests/                     # Test suites
├── docs/                      # Documentation
└── docker-compose.yml         # Container orchestration
```

---

## Key Features

### 1. Personalized Recommendations

The user picks one of several scoring algorithms, which rank content using:
- Historical tag preferences (the user's likes/views ratio per tag)
- Post metadata (the site score, and the score per hour of the post's age)

The **adaptive** algorithm computes 20 metrics per post, normalizes each one across the batch (z-scores)
and combines them with weights learned for each user. It retrains at the end of each session, with a pairwise
hinge ranking loss and the Adam optimizer, implemented in pure NumPy.

### 2. API Client Pool with Per-Request Routing

Every request to the external content API goes through a client pool, which routes it to the one key it may
use:
- **A user's own key** serves only that user's requests, at once. It is in the pool only while the user has a
  session or another key use open.
- **The bot's own key** serves everything else, one request at a time, in turns by tier: guests within their
  daily norm, then guests past it, then the bot's background work.
- **No route** fails at once with an error, instead of waiting in a queue.

```
┌─────────────────────────────────────────────────────────────────┐
│                         APIClientPool                           │
│                                                                 │
│   request ──▶ route by requester                                │
│                 │                                               │
│                 ├─ has own key ──▶ ┌──────────────┐             │
│                 │                  │ user client  │ (one per    │
│                 │                  └──────────────┘  user key)  │
│                 │                                               │
│                 ├─ guest / bot ──▶ turns by tier ──▶ ┌─────────┐│
│                 │                                    │  tech   ││
│                 │                                    │ client  ││
│                 │                                    └─────────┘│
│                 └─ no route ──▶ error, at once                  │
└─────────────────────────────────────────────────────────────────┘
```

Each client has its own rate limit. After three confirmed authentication failures in a row, a user's key leaves
the pool, and the bot's key retries its own validation with backoff.

### 3. Multi-Language Support

Localization system with:
- 5 languages: English, Russian, Spanish, French, German
- String templates with named placeholders
- A translation guide for adding a language

### 4. Production-Ready Infrastructure

- **Health checks**: Automatic container health monitoring
- **Metrics**: Prometheus-compatible `/metrics` endpoint
- **Backups**: Scheduled PostgreSQL backups, every 6 hours
- **Logging**: Structured logging with context

---

## Infrastructure Diagram

```
┌─────────────────────────────────────────┐
│         Production Environment           │
│           (ARM64 Server)                 │
├─────────────────────────────────────────┤
│  ┌─────────┐  ┌──────────┐  ┌────────┐ │
│  │   Bot   │  │PostgreSQL│  │ Redis  │ │
│  │ :8000   │  │  :5432   │  │ :6379  │ │
│  └─────────┘  └──────────┘  └────────┘ │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │  Prometheus  │  │     Grafana     │ │
│  │    :9090     │  │     :3000       │ │
│  └──────────────┘  └─────────────────┘ │
│  ┌──────────────┐  ┌─────────────────┐ │
│  │     Loki     │  │    Promtail     │ │
│  │    :3100     │  │  (log shipper)  │ │
│  └──────────────┘  └─────────────────┘ │
│  ┌───────────────────────────────────┐ │
│  │  node_exporter (host metrics)     │ │
│  └───────────────────────────────────┘ │
└─────────────────────────────────────────┘
```

---

## Database Schema

The application uses PostgreSQL with SQLModel ORM:

| Table | Purpose |
|-------|---------|
| `users` | User settings, statistics, credentials |
| `tags` | Global tag definitions |
| `user_tags` | User-specific tag states and like/view counts |
| `user_posts` | User's rated content history |

These are the core tables; the schema has 14 in all. See [Database Schema](docs/DATABASE_SCHEMA.md) for the ERD
of the core tables.

---

## CI/CD Pipeline

**CI** runs on every push to `develop` (pushes that touch only docs are skipped). It has three jobs, which
run in parallel on Python 3.13:

1. **Test**: startup checks, Alembic migrations against a PostgreSQL 15 service container, smoke tests, then
   the full pytest suite with coverage. mypy and an AST analysis also run here, but they only report: they
   do not fail the build.
2. **Lint**: the pre-commit hooks, including ruff and ruff-format. They only report too. This job also checks
   the Prometheus config and alert rules with `promtool` and runs unit tests for the alert rules. Those checks
   do fail the build.
3. **Security**: bandit (static analysis), pip-audit (known vulnerabilities in dependencies) and gitleaks
   (secrets across the full git history). Each one can fail the build.

```
                  push to develop
                         │
       ┌─────────────────┼─────────────────┐
       ▼                 ▼                 ▼
┌─────────────┐   ┌─────────────┐   ┌─────────────┐
│ Test (3.13) │   │    Lint     │   │  Security   │
│ pytest,     │   │ pre-commit  │   │ bandit,     │
│ migrations, │   │ (ruff),     │   │ pip-audit,  │
│ mypy        │   │ promtool    │   │ gitleaks    │
└─────────────┘   └─────────────┘   └─────────────┘
```

**CD** is a second workflow, which runs on a push to `master`. It runs the startup checks, migrations and
smoke tests, then builds a multi-architecture image (amd64/arm64), pushes it to GitHub Container Registry and
deploys it to the production server.

---

## Design Patterns

### 1. Dependency Injection

The scoring service receives its dependencies through its constructor:

```python
class ScoringService:
    def __init__(
        self,
        post_provider: IPostProvider,
        rated_posts_repo: IRatedPostsRepository,
        *,
        blocklist_provider: Callable[[int | None], TagBlocklist | None],
        on_blocked: Callable[[Sequence[BlockHit]], None],
    ) -> None: ...
```

### 2. Interface Segregation

Small, focused interfaces:

```python
class IPostProvider(ABC):
    @abstractmethod
    async def get_posts_batch(
        self, tag_names: Iterable[HTML_escaped_str], api_pid: UInt64, ...
    ) -> tuple[API_Post_Data, ...]: ...

    @abstractmethod
    async def get_posts_iterator(
        self, tag_names: Iterable[HTML_escaped_str], ...
    ) -> AsyncIterator[tuple[API_Post_Data, ...]]: ...

    @abstractmethod
    async def get_single_post(
        self, post_id: UInt64, priority: RequestPriority | None = None
    ) -> API_Post_Data | None: ...
```

### 3. Immutable Data Models

Pydantic models are immutable (`frozen=True`) and strictly validated (`strict=True`):

```python
class UserRecordResponse(BaseModel):
    model_config = ConfigDict(frozen=True, strict=True, arbitrary_types_allowed=True)
    posts_liked: UInt64 = Field(ge=0)
    posts_total: UInt64 = Field(ge=0)
    sessions_total: UInt64 = Field(ge=0)
    ...
```

---

## Documentation

| Document | Description |
|----------|-------------|
| [Architecture](docs/ARCHITECTURE.md) | System architecture with Mermaid diagrams |
| [Database Schema](docs/DATABASE_SCHEMA.md) | ERD and model documentation |

---

## License

MIT License - see [LICENSE](LICENSE) for details.

---

## Author

Built with modern Python practices and production-ready infrastructure patterns.
