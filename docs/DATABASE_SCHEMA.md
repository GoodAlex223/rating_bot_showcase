# Database Schema Documentation

This document describes the core tables of the PostgreSQL schema, with their relationships and constraints. It
is not exhaustive. The schema has 14 tables, and the ones not covered here hold payment reconciliation records,
learned ranking weights, an admin-managed tag filter and pre-built sessions.

In the real schema, some column, index and constraint names include the name of the external content source.
This document leaves the source's name out and writes `source` in its place, as in `source_type`.

---

## Table of Contents

- [Overview](#overview)
- [Entity Relationship Diagram](#entity-relationship-diagram)
- [Tables](#tables)
- [Indexes](#indexes)
- [Constraints](#constraints)
- [Data Types](#data-types)
- [Migrations](#migrations)

---

## Overview

The database uses PostgreSQL 15 with SQLModel ORM (SQLAlchemy 2.0 + Pydantic).

**Key Features:**
- Automatic timestamp tracking (created_at, updated_at)
- Cascade delete relationships
- Indexes for the bot's common lookups
- Check constraints for data integrity

---

## Entity Relationship Diagram

```mermaid
erDiagram
    USERS ||--o{ USER_TAGS : "has"
    USERS ||--o{ USER_POSTS : "rates"
    USERS ||..o{ DONATIONS : "makes (no FK)"
    USERS ||..o{ SESSION_RATINGS : "rates (no FK)"
    TAGS ||--o{ USER_TAGS : "categorizes"

    USERS {
        bigint user_id PK "Telegram user ID"
        bigint posts_liked "Total liked posts"
        bigint posts_total "Total viewed posts"
        bigint sessions_total "Total sessions"
        boolean bot_blocked "User blocked bot"
        boolean auto_subscribe_artist_on_like "Auto-subscribe setting"
        boolean auto_fetch_original_on_like "Auto-fetch setting"
        varchar source_api_access_credentials "Encrypted API credentials"
        float source_credentials_requests_per_second "API rate limit"
        timestamp last_session_end_time "Last activity"
        smallint user_status "Status flag"
        timestamp created_at "Record creation"
        timestamp updated_at "Last update"
    }

    TAGS {
        bigint tag_id PK "Auto-increment ID"
        text tag_name UK "HTML-escaped tag name"
        smallint source_type "Tag type classification"
        timestamp created_at "Record creation"
        timestamp updated_at "Last update"
    }

    USER_TAGS {
        int id PK "Auto-increment ID"
        bigint user_id FK "References users"
        bigint tag_id FK "References tags"
        bigint n_posts_liked "Liked posts with tag"
        bigint total_posts_viewed "Viewed posts with tag"
        smallint state "Tag state for user"
        timestamp created_at "Record creation"
        timestamp updated_at "Last update"
    }

    USER_POSTS {
        int id PK "Auto-increment ID"
        bigint user_id FK "References users"
        bigint post_id "External post ID"
        smallint score "Rating: -1, 0, 1"
        timestamp created_at "Record creation"
        timestamp updated_at "Last update"
    }

    DONATIONS {
        int id PK "Auto-increment ID"
        bigint user_id "Telegram user ID"
        varchar telegram_payment_charge_id UK "Payment reference"
        varchar provider_payment_charge_id "Provider reference"
        int amount "Stars amount"
        varchar currency "Currency code"
        timestamptz refunded_at "Refund timestamp"
        varchar refund_reason "Refund reason"
        timestamptz created_at "Donation time"
        timestamptz updated_at "Last update"
    }

    SESSION_RATINGS {
        int id PK "Session ID"
        bigint user_id "Telegram user ID"
        int master_session_id FK "Master session (self-reference)"
        int rating "1-5 stars"
        timestamptz session_start_time "Session start"
        int posts_viewed "Posts in session"
        int posts_liked "Likes in session"
        int posts_disliked "Dislikes in session"
        int posts_skipped "Skips in session"
        timestamptz created_at "Session end"
        timestamptz updated_at "Last update"
    }

    UNDERAGE_USERS {
        bigint user_id PK "Telegram user ID"
        smallint birth_year "Year of birth"
        timestamp created_at "Record creation"
        timestamp updated_at "Last update"
    }
```

---

## Tables

### users

Primary table storing user information and settings.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `user_id` | BIGINT | PK | Telegram user ID |
| `posts_liked` | BIGINT | NOT NULL (model default 0) | Total posts liked |
| `posts_total` | BIGINT | NOT NULL (model default 0) | Total posts viewed |
| `sessions_total` | BIGINT | NOT NULL (model default 0) | Sessions saved (counted when a session's results are saved) |
| `bot_blocked` | BOOLEAN | NOT NULL, DEFAULT FALSE | User blocked bot |
| `auto_subscribe_artist_on_like` | BOOLEAN | NOT NULL, DEFAULT FALSE | Auto-subscribe to artist on like |
| `auto_fetch_original_on_like` | BOOLEAN | NOT NULL, DEFAULT FALSE | Auto-fetch original file on like |
| `source_api_access_credentials` | VARCHAR(500) | NULL | Encrypted API credentials |
| `source_credentials_requests_per_second` | FLOAT | NULL, CHECK 0-10 | User rate limit |
| `last_session_end_time` | TIMESTAMP | DEFAULT NOW() | Last activity timestamp |
| `user_status` | SMALLINT | NOT NULL (model default 0), CHECK IN (-1, 0) | -1 = banned, 0 = normal |
| `created_at` | TIMESTAMP | NOT NULL, DEFAULT NOW() | Record creation time |
| `updated_at` | TIMESTAMP | NOT NULL | Last modification time |

**Check Constraints:**
- `posts_liked <= posts_total`
- `source_credentials_requests_per_second` between 0.0 and 10.0
- `user_status IN (-1, 0)`

---

### tags

Global tag definitions with type classification.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `tag_id` | BIGINT | PK, AUTO | Tag identifier |
| `tag_name` | TEXT | UNIQUE, NOT NULL | HTML-escaped tag name |
| `source_type` | SMALLINT | NULL | Tag type (see [Tag Types](#tag-types-source_type)); NULL until the type is looked up |
| `created_at` | TIMESTAMP | NOT NULL | Record creation time |
| `updated_at` | TIMESTAMP | NOT NULL | Last update time |

---

### user_tags

User-specific tag preferences and statistics.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PK, AUTO | Record identifier |
| `user_id` | BIGINT | FK → users, CASCADE | User reference |
| `tag_id` | BIGINT | FK → tags, CASCADE | Tag reference |
| `n_posts_liked` | BIGINT | NOT NULL (model default 0) | Posts liked with this tag |
| `total_posts_viewed` | BIGINT | NOT NULL (model default 0) | Posts viewed with this tag |
| `state` | SMALLINT | NOT NULL (model default 0), CHECK IN (-2, -1, 0, 1) | -2 = banned, -1 = sensitive, 0 = neutral, 1 = subscribed |
| `created_at` | TIMESTAMP | NOT NULL | Record creation time |
| `updated_at` | TIMESTAMP | NOT NULL | Last update time |

**Unique Constraint:** (`user_id`, `tag_id`)

**Check Constraint:** `total_posts_viewed >= n_posts_liked`

---

### user_posts

User's content rating history.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PK, AUTO | Record identifier |
| `user_id` | BIGINT | FK → users, CASCADE | User reference |
| `post_id` | BIGINT | NOT NULL | External post identifier |
| `score` | SMALLINT | NOT NULL, CHECK -1 to 1 | Rating: -1=dislike, 0=skip, 1=like |
| `created_at` | TIMESTAMP | NOT NULL | First save of the rating (ratings are written in a batch when the session is saved) |
| `updated_at` | TIMESTAMP | NOT NULL | Last update time |

**Unique Constraint:** (`user_id`, `post_id`)

---

### donations

Payment tracking for Telegram Stars donations.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PK, AUTO | Donation identifier |
| `user_id` | BIGINT | NOT NULL | Telegram user ID |
| `telegram_payment_charge_id` | VARCHAR(255) | UNIQUE, NOT NULL | Telegram payment reference |
| `provider_payment_charge_id` | VARCHAR(255) | NULL | Provider payment reference |
| `amount` | INT | NOT NULL (>= 1 is checked in code, not by the database) | Amount in Stars |
| `currency` | VARCHAR(10) | NOT NULL, DEFAULT 'XTR' | Currency code |
| `refunded_at` | TIMESTAMPTZ | NULL | Refund timestamp |
| `refund_reason` | VARCHAR(500) | NULL | Refund reason |
| `created_at` | TIMESTAMPTZ | NOT NULL | Donation time |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Last update time |

`user_id` has no foreign key to `users`: donation records are kept when an account is deleted.

---

### session_ratings

User session feedback and statistics.

| Column | Type | Constraints | Description |
|--------|------|-------------|-------------|
| `id` | INT | PK, AUTO | Session identifier |
| `user_id` | BIGINT | NOT NULL | Telegram user ID |
| `master_session_id` | INT | NULL, FK → session_ratings(id), CASCADE | Master session (NULL on the master itself) |
| `rating` | INT | NULL, CHECK 1-5 | User rating (1-5 stars) |
| `session_start_time` | TIMESTAMPTZ | NOT NULL | Session start time |
| `posts_viewed` | INT | NOT NULL, DEFAULT 0 | Posts viewed in session |
| `posts_liked` | INT | NOT NULL, DEFAULT 0 | Posts liked in session |
| `posts_disliked` | INT | NOT NULL, DEFAULT 0 | Posts disliked in session |
| `posts_skipped` | INT | NOT NULL, DEFAULT 0 | Posts skipped in session |
| `created_at` | TIMESTAMPTZ | NOT NULL | Session end time |
| `updated_at` | TIMESTAMPTZ | NOT NULL | Last update time |

The table has more columns than shown here, such as the algorithm used and per-post ranker attribution.

---

## Indexes

### Performance Indexes

```sql
-- Users table
CREATE INDEX idx_users_user_status ON users(user_status);
CREATE INDEX idx_users_bot_blocked ON users(bot_blocked);

-- Tags table
CREATE INDEX idx_tags_source_type_updated_at ON tags(source_type, updated_at);

-- User tags table
CREATE INDEX idx_user_tag_user_id_state ON user_tags(user_id, state);
CREATE INDEX idx_user_tag_tag_id_state ON user_tags(tag_id, state);
CREATE INDEX idx_user_tag_user_id_tag_id ON user_tags(user_id, tag_id);
CREATE INDEX idx_user_tag_user_id ON user_tags(user_id);
CREATE INDEX idx_user_tag_tag_id ON user_tags(tag_id);

-- User posts table
CREATE INDEX idx_user_post_user_id_score ON user_posts(user_id, score);
CREATE INDEX idx_user_post_user_id ON user_posts(user_id);
CREATE INDEX idx_user_post_post_id ON user_posts(post_id);

-- Donations table
CREATE INDEX idx_donations_user_id ON donations(user_id);
CREATE INDEX idx_donations_created_at ON donations(created_at);
CREATE INDEX idx_donations_refunded ON donations(refunded_at);

-- Session ratings table
CREATE INDEX idx_session_ratings_user_id ON session_ratings(user_id);
CREATE INDEX idx_session_ratings_created_at ON session_ratings(created_at);
CREATE INDEX idx_session_ratings_master_session_id ON session_ratings(master_session_id);
```

---

## Constraints

### Check Constraints

```sql
-- Users table
ALTER TABLE users ADD CONSTRAINT check_posts_liked_lte_total
    CHECK (posts_liked <= posts_total);

ALTER TABLE users ADD CONSTRAINT check_source_rps_bounds
    CHECK (source_credentials_requests_per_second IS NULL OR
           (source_credentials_requests_per_second >= 0.0 AND
            source_credentials_requests_per_second <= 10.0));

-- User tags table
ALTER TABLE user_tags ADD CONSTRAINT check_posts_viewed_gte_liked
    CHECK (total_posts_viewed >= n_posts_liked);

-- Session ratings table
ALTER TABLE session_ratings ADD CONSTRAINT check_session_rating_bounds
    CHECK (rating IS NULL OR (rating >= 1 AND rating <= 5));
```

### Foreign Keys

| Column | References | ON DELETE |
|--------|------------|-----------|
| `user_tags.user_id` | `users(user_id)` | CASCADE |
| `user_tags.tag_id` | `tags(tag_id)` | CASCADE |
| `user_posts.user_id` | `users(user_id)` | CASCADE |
| `session_ratings.master_session_id` | `session_ratings(id)` | CASCADE |

`donations.user_id`, `session_ratings.user_id` and `underage_users.user_id` have no foreign key to `users`. When an
account is deleted, the bot deletes its session ratings and underage record explicitly and keeps its donation
records.

---

## Data Types

### Custom Types

Each custom type is a Python class with its own SQLAlchemy column type. A value outside the allowed set raises an
error when it is created.

| Type | Python Type | Database Type | Values |
|------|-------------|---------------|--------|
| `UInt64` | `int` subclass | BIGINT | 0 to 2^63-1 |
| `UInt16` | `int` subclass | SMALLINT | 0 to 65535 in Python; used only for `birth_year` |
| `StateType` | `int` subclass | SMALLINT | -2=banned, -1=sensitive, 0=neutral, 1=subscribed |
| `ScoreType` | `int` subclass | SMALLINT | -1=dislike, 0=skip, 1=like |
| `TagType` | `int` subclass | SMALLINT | Tag classification (see below) |
| `UserStatusType` | `int` subclass | SMALLINT | -1=banned, 0=normal |
| `HTML_escaped_str` | wrapper class (not a `str` subclass) | TEXT | HTML-escaped string |

### Tag Types (source_type)

| Value | Meaning |
|-------|---------|
| 0 | General |
| 1 | Artist |
| 3 | Copyright |
| 4 | Character |
| 5 | Meta |
| 10 | User |
| -1 | Not Found |

### State Types (user_tags.state)

| Value | Meaning | Behavior |
|-------|---------|----------|
| -2 | Banned | Posts with the tag are left out of sessions, unless the user types the tag into a search; then the ban is lifted for that session |
| -1 | Sensitive | Posts with the tag come with a warning that names it |
| 0 | Neutral | Default: no filter, no warning |
| 1 | Subscribed | The user follows the tag; a session can search the followed tags |

---

## Migrations

Migrations are managed with Alembic.

### Common Commands

```bash
# Create new migration
alembic revision --autogenerate -m "description"

# Apply all migrations
alembic upgrade head

# Rollback one migration
alembic downgrade -1

# Show migration history
alembic history

# Show current revision
alembic current
```

### How Migrations Run

- The container's entrypoint runs `alembic upgrade head` before it starts the bot, so every deploy migrates first.
- CI applies the full migration chain to a PostgreSQL 15 service container before the test suite runs.
- The migration engine is created with `hide_parameters=True`, so a failed statement never prints its bound values.

---

## Timestamp Synchronization

The `TimestampModel` base class provides automatic timestamp management:

```python
class TimestampModel(SQLModel):
    created_at: datetime = Field(
        default_factory=lambda: datetime.now(UTC),
        sa_column_kwargs={"server_default": text("CURRENT_TIMESTAMP")},
    )
    updated_at: datetime = Field(
        default_factory=lambda: datetime.now(UTC),
        sa_column_kwargs={"onupdate": text("CURRENT_TIMESTAMP")},
    )
```

`users`, `underage_users`, `tags`, `user_tags` and `user_posts` inherit from it. `donations` and
`session_ratings` define their own timezone-aware timestamps.

**Behavior:**
- On INSERT: the model's `default_factory` supplies `created_at`; the server default covers inserts that leave it
  out. On the five inheriting tables, a `BEFORE INSERT` trigger then sets `updated_at = created_at`. (On `tags`, it
  keeps the epoch-zero `updated_at` of a tag whose type has not been looked up yet.)
- On UPDATE: SQLAlchemy's `onupdate` adds `updated_at = CURRENT_TIMESTAMP` to UPDATE statements the bot issues
  through SQLAlchemy. It is not a database trigger, so an `INSERT … ON CONFLICT DO UPDATE` upsert changes
  `updated_at` only if the statement sets it.

---

*See [Architecture](ARCHITECTURE.md) for system design documentation.*
