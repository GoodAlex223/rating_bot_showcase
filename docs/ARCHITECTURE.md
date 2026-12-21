# Architecture Documentation

This document describes the system architecture, design decisions, and component interactions.

---

## Table of Contents

- [Overview](#overview)
- [Hexagonal Architecture](#hexagonal-architecture)
- [Layer Diagrams](#layer-diagrams)
- [Data Flow](#data-flow)
- [Component Interactions](#component-interactions)
- [API Client Pool](#api-client-pool)
- [Infrastructure Topology](#infrastructure-topology)
- [Design Patterns](#design-patterns)
- [Exception Hierarchy](#exception-hierarchy)

---

## Overview

The application uses a **Ports and Adapters** (hexagonal) structure around its core path: scoring posts and
delivering them. Other Telegram handlers still call the database module directly.

- **Testability**: the external API and the rated-posts store sit behind interfaces, with in-memory mock
  implementations for tests
- **Flexibility**: the scoring service receives its post provider and rated-posts repository through its
  constructor, so tests swap the real API and PostgreSQL for mocks
- **Maintainability**: the post filter, the scorer and the learned-weight math in `main/domain/` have no I/O

---

## Hexagonal Architecture

```mermaid
graph TB
    subgraph "Presentation - python-telegram-bot"
        TG[telegram_bot/<br/>conversation and callback handlers]
        UH[user/handlers/<br/>session, settings, onboarding]
    end

    subgraph "Application Layer"
        SS[ScoringService]
        BLS[Tag blocklist service]
    end

    subgraph "Domain Layer"
        SC[Scoring algorithms,<br/>post filter, scorer]
        BL[Tag blocklist matcher]
        VL[Validators]
    end

    subgraph "Ports - interfaces/"
        IPP[IPostProvider]
        ITD[ITagDataProvider]
        IRP[IRatedPostsRepository]
    end

    subgraph "Adapters"
        API[External API adapters<br/>via APIClientPool]
        PG[PostgresRatedPostsRepository]
        MK[Mock implementations<br/>used by tests]
    end

    DBM[(db/ module)]

    TG --> UH
    UH --> SS
    UH --> BLS
    UH --> VL
    UH -->|PostNodeManager| IPP
    UH -->|PostNodeManager| ITD
    UH -.->|direct calls| DBM

    SS --> SC
    SS --> BL
    SS --> IPP
    SS --> IRP
    BLS --> BL

    IPP -.-> API
    ITD -.-> API
    IRP -.-> PG
    PG --> DBM
    IPP -.-> MK
    ITD -.-> MK
    IRP -.-> MK
```

---

## Layer Diagrams

### Layer Responsibilities

```mermaid
graph LR
    subgraph "1. Telegram Layer"
        CMD[Command Handlers]
        CB[Callback Handlers]
        CV[Conversation Handlers]
        FM[Localized texts,<br/>5 languages]
    end

    subgraph "2. Application Layer"
        UC[Use Case Orchestration]
    end

    subgraph "3. Domain Layer"
        BL[Scoring, filtering,<br/>validation, blocklist rules]
        DM[Frozen dataclass models]
    end

    subgraph "4. Infrastructure Layer"
        EX[External API adapters<br/>and client pool]
        DB[PostgreSQL access<br/>and transactions]
        CH[Redis cache, optional]
    end

    CMD --> UC
    CB --> UC
    CV --> UC
    CV -.->|some handlers| DB
    UC --> BL
    UC --> EX
    UC --> DB
    EX --> CH
    DB --> CH
```

The bot starts without Redis: caching is optional, and a missing Redis only logs a warning.

### Directory Structure

```mermaid
graph TD
    ROOT[project/] --> MAIN[main/]
    ROOT --> DB[db/]
    ROOT --> ALEMBIC[alembic/]
    ROOT --> TESTS[tests/]
    ROOT --> DOCS[docs/]

    MAIN --> TB[telegram_bot/]
    MAIN --> USER[user/handlers/]
    MAIN --> APP[application/]
    MAIN --> DOM[domain/]
    MAIN --> INFRA[infrastructure/]
    MAIN --> LANGS[langs/]

    DOM --> SCORE[scoring/]
    DOM --> HAND[handlers/]

    INFRA --> IFACE[interfaces/]
    INFRA --> IAPI[api/]
    INFRA --> IDB[database/]
    INFRA --> ITG[telegram/]
    INFRA --> MOCKS[mocks/]

    DB --> MODELS[models.py]
    DB --> REPOS[repositories/]
    ALEMBIC --> MIG[versions/]
```

---

## Data Flow

### Request Processing Flow

```mermaid
sequenceDiagram
    participant U as User
    participant H as Telegram handlers
    participant SS as ScoringService
    participant API as External API via client pool
    participant DB as PostgreSQL

    U->>H: Start a session
    H->>DB: Load tag statistics if the algorithm needs them
    H->>SS: score_posts(request)
    loop batches until N posts
        SS->>API: Next batch of posts
        SS->>DB: Which of them the user already rated
        SS->>SS: Filter and score in the domain layer
    end
    SS-->>H: Scores
    H->>U: Posts one at a time with rating buttons
    U->>H: Ratings, kept for the session
    U->>H: /stop
    H->>DB: Save the session in one transaction
    H-)H: Retrain the learned ranker in the background
```

### Recommendation Flow

```mermaid
flowchart TD
    START([User starts a session]) --> LOAD[Load user tag statistics<br/>if the algorithm uses them]
    LOAD --> FETCH[Fetch a batch of candidate<br/>posts from the API]
    FETCH --> FILTER[Drop rated, banned-tag,<br/>blocklisted and repeated posts]
    FILTER --> SCORE[Score with the chosen algorithm:<br/>tag-statistics formulas or a<br/>per-user learned linear ranker]
    SCORE --> ENOUGH{N posts?}
    ENOUGH -->|no| FETCH
    ENOUGH -->|yes| RANK[Sort by score, keep top N]
    RANK --> SEND([Send posts one by one])
```

The default algorithm is a log-probability formula over the user's per-tag like rates. The `adaptive` algorithm
is a linear ranker whose per-user weights are retrained at the end of each session (pairwise hinge loss, Adam,
pure NumPy). Batch algorithms score once, after fetching; the diagram leaves that out to stay simple.

---

## Component Interactions

### Service Dependencies

```mermaid
graph TD
    SS[ScoringService] --> SEL[select_algorithm]
    SS --> FIL[filter_posts_batch]
    SS --> SCR[post_scorer]
    SS --> BL[TagBlocklist]
    SS --> IPP[IPostProvider]
    SS --> IRP[IRatedPostsRepository]
    PNM[PostNodeManager] --> IPP
    PNM --> ITD[ITagDataProvider]
```

### Dependency Injection

```mermaid
classDiagram
    class ScoringService {
        -IPostProvider _post_provider
        -IRatedPostsRepository _rated_posts_repo
        -blocklist_provider
        -on_blocked
        +score_posts(request)
        +get_sorted_post_ids(request)
        +score_single_batch(posts, request)
    }

    class IPostProvider {
        <<interface>>
        +get_posts_batch()
        +get_posts_iterator()
        +get_single_post()
    }

    class IRatedPostsRepository {
        <<interface>>
        +get_rated_post_ids()
        +get_rated_post_ids_gen()
        +add_rated_post()
    }

    class MockPostProvider
    class PostgresRatedPostsRepository
    class MockRatedPostsRepository

    ScoringService --> IPostProvider
    ScoringService --> IRatedPostsRepository

    IPostProvider <|.. MockPostProvider
    IRatedPostsRepository <|.. PostgresRatedPostsRepository
    IRatedPostsRepository <|.. MockRatedPostsRepository
```

In production, `IPostProvider` is implemented by the external API adapter, which sends its requests through the
API client pool.

---

## API Client Pool

### Pool Architecture

```mermaid
graph TB
    REQ[API request with requester id] --> ROUTE{Route}

    subgraph "APIClientPool"
        UC[User clients<br/>one per user key, in the pool<br/>only while a window is open]
        TURNS[Turns on the bot key<br/>1. guests within daily norm<br/>2. guests past norm<br/>3. bot background work]
        TC[Technical client<br/>bot key, created at startup]
    end

    ROUTE -->|requester has a registered key| UC
    ROUTE -->|guest or bot work| TURNS
    TURNS -->|one request at a time| TC
    ROUTE -->|no route| ERR[RequesterClientUnavailableError]
```

A user's key serves only that user's requests. Each client has its own rate limit. Request priority (HIGH for
user requests, LOW for background work) only sets how long a request may wait while the bot key is missing or
self-healing. Guest access is behind a feature flag.

### Request Flow

```mermaid
sequenceDiagram
    participant REQ as Request
    participant POOL as APIClientPool
    participant TURNS as Bot-key turns
    participant API as External API

    REQ->>POOL: acquire_client(priority, requester)
    alt requester has a registered key
        POOL-->>REQ: requester's own client, at once
    else guest or bot work
        POOL->>TURNS: wait for a turn
        TURNS-->>POOL: turn granted
        POOL-->>REQ: technical client
    else no route
        POOL-->>REQ: RequesterClientUnavailableError
    end
    REQ->>API: request on the rate-limited client
    API-->>REQ: response
    REQ->>POOL: release_client
```

### User Key Lifecycle

```mermaid
stateDiagram-v2
    [*] --> NotInPool
    NotInPool --> InPool: first window opens
    InPool --> InPool: window opened or closed
    InPool --> NotInPool: last window closes
    InPool --> NotInPool: dropped

    note right of InPool
        Windows: a session, a one-off key use,
        or a task started inside one.
        Dropped: key or data deleted, bot blocked,
        session reset, 3 confirmed auth failures in a row.
        The key serves only its owner's requests.
    end note
```

---

## Infrastructure Topology

### Production Environment

```mermaid
graph TB
    subgraph "Docker network - production compose"
        BOT[Bot<br/>metrics and health :8000]
        PG[(PostgreSQL)]
        RD[(Redis cache)]
        PROM[Prometheus :9090]
        NE[node_exporter]
        LOKI[Loki :3100]
        PT[Promtail]
        GRAF[Grafana :3000]
    end

    TGAPI((Telegram Bot API))
    EXT((External content API))

    BOT -->|long polling| TGAPI
    BOT --> EXT
    BOT --> PG
    BOT --> RD
    PROM -->|scrapes| BOT
    PROM -->|scrapes| NE
    PT -->|ships logs| LOKI
    GRAF -->|queries| PROM
    GRAF -->|queries| LOKI
```

pgAdmin is available only in the local and dev compose files (an `admin` profile), not in production.

### Container Dependencies

```mermaid
graph LR
    subgraph "Startup order - depends_on"
        PG[PostgreSQL] -->|healthy| BOT[Bot]
        RD[Redis] -->|healthy| BOT
        PROM[Prometheus] --> GRAF[Grafana]
        LOKI[Loki] --> GRAF
        LOKI --> PT[Promtail]
    end
```

---

## Design Patterns

### Patterns Used

```mermaid
mindmap
  root((Design<br/>Patterns))
    Structural
      Ports and Adapters on the scoring path
      Repository Pattern
      Adapter Pattern
    Behavioral
      Dependency Injection
      Strategy Pattern
      State Machine
    Creational
      Factory functions
      Module-level singleton pool
    Concurrency
      Async/Await
      DB connection pool
      Tiered turn queue
```

### State Machine (Main Conversation)

```mermaid
stateDiagram-v2
    [*] --> Onboarding: /start
    state Onboarding {
        [*] --> Language
        Language --> AgeCheck
        AgeCheck --> DocsConsent
        DocsConsent --> ApiKey
        ApiKey --> [*]
    }
    Onboarding --> MainMenu
    MainMenu --> StartMenu: Home
    MainMenu --> Settings: Settings
    MainMenu --> TagRecommendations: /tags
    Settings --> MainMenu: Back
    TagRecommendations --> MainMenu: done
    StartMenu --> RatingPosts: start a session
    RatingPosts --> SessionRating: /stop
    SessionRating --> StartMenu: session rated
    StartMenu --> MainMenu: Back

    note right of RatingPosts
        Posts arrive one at a time with
        like, dislike and skip buttons
    end note
```

It is built on python-telegram-bot's `ConversationHandler`. A returning user skips the onboarding steps they have
already done.

---

## Exception Hierarchy

```mermaid
classDiagram
    Exception <|-- APIError
    APIError <|-- InvalidAPIResponseError
    APIError <|-- InvalidCredentialsError
    APIError <|-- NoClientsAvailableError
    APIError <|-- TagCheckUnavailableError
    NoClientsAvailableError <|-- RequesterClientUnavailableError
    NoClientsAvailableError <|-- UpstreamUnavailableError
    NoClientsAvailableError <|-- BlocklistUnavailableError
    Exception <|-- GuestRefusedError
    GuestRefusedError <|-- SearchRefusedError
    Exception <|-- DatabaseError
    DatabaseError <|-- UserNotFoundError
    DatabaseError <|-- SessionSaveError
    DatabaseError <|-- CommitOutcomeUnknownError
    DatabaseError <|-- TagStateReadError
    DatabaseError <|-- LanguageReadError
```

API and pool errors are defined in `main/exceptions.py`, database errors in `db/exceptions.py`. Every class shown
is raised by the bot.

### Error Handling Strategy

```mermaid
flowchart TD
    ERR([Error]) --> TYPE{Kind}

    TYPE -->|Invalid user input| INP[Localized hint,<br/>stay on the same step]
    TYPE -->|Telegram send failed| TGS[Retry the send,<br/>wait out flood limits]
    TYPE -->|API key rejected 401 or 403| CRED[Retry on the same key.<br/>3rd failure in a row:<br/>a user key leaves the pool,<br/>the bot key self-heals with backoff]
    TYPE -->|No API client available| UNAV[Localized temporarily-unavailable<br/>message to the user]
    TYPE -->|Session save failed| SAVE[Retry once, unless the commit<br/>itself failed, then tell the<br/>user and the developer]
    TYPE -->|Anything unhandled| UNK[Log with traceback,<br/>send the developer a summary<br/>and the traceback file]
```

---

## Future Architecture Considerations

1. **Event-Driven Architecture**: Add event bus for decoupling components
2. **CQRS**: Separate read and write models for complex queries
3. **Microservices**: Split into independent services if scaling needed
4. **Message Queue**: Add RabbitMQ/Kafka for async processing

---

*See [Database Schema](DATABASE_SCHEMA.md) for data model documentation.*
