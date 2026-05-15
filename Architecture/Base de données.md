---
date: 2026-05-14
tags: [architecture, bdd, postgresql]
---

# Base de données — PostgreSQL

## Diagramme des tables

```
users ──────────────────────────────────────────────┐
  id, email, name, role, avatar_url                  │
  created_at, updated_at                             │
       │                                             │
       │ 1                                           │ 1
       ▼ N                                           ▼ N
    posts ──────────── post_tags ──────── tags       comments
      id, title, slug     post_id           id         id, content
      content, excerpt    tag_id            name        post_id
      status, slug                          slug        user_id
      author_id (FK)                                    parent_id
      category_id (FK)                                  status
      published_at
           │
           │ N
           ▼ 1
       categories
         id, name, slug
         parent_id (self)
```

---

## Schéma SQL

```sql
-- Extensions
CREATE EXTENSION IF NOT EXISTS "uuid-ossp";

-- Utilisateurs
CREATE TABLE users (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  email       TEXT NOT NULL UNIQUE,
  name        TEXT NOT NULL,
  role        TEXT NOT NULL DEFAULT 'reader' CHECK (role IN ('admin', 'author', 'reader')),
  avatar_url  TEXT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Catégories (hiérarchiques)
CREATE TABLE categories (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name        TEXT NOT NULL,
  slug        TEXT NOT NULL UNIQUE,
  description TEXT,
  parent_id   UUID REFERENCES categories(id) ON DELETE SET NULL,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Articles
CREATE TABLE posts (
  id           UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  title        TEXT NOT NULL,
  slug         TEXT NOT NULL UNIQUE,
  content      TEXT NOT NULL DEFAULT '',
  excerpt      TEXT,
  status       TEXT NOT NULL DEFAULT 'draft' CHECK (status IN ('draft', 'published', 'archived')),
  author_id    UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  category_id  UUID REFERENCES categories(id) ON DELETE SET NULL,
  published_at TIMESTAMPTZ,
  created_at   TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at   TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Tags
CREATE TABLE tags (
  id         UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  name       TEXT NOT NULL,
  slug       TEXT NOT NULL UNIQUE,
  created_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Liaison posts ↔ tags
CREATE TABLE post_tags (
  post_id UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  tag_id  UUID NOT NULL REFERENCES tags(id) ON DELETE CASCADE,
  PRIMARY KEY (post_id, tag_id)
);

-- Commentaires (avec réponses imbriquées)
CREATE TABLE comments (
  id         UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  post_id    UUID NOT NULL REFERENCES posts(id) ON DELETE CASCADE,
  user_id    UUID NOT NULL REFERENCES users(id) ON DELETE CASCADE,
  parent_id  UUID REFERENCES comments(id) ON DELETE CASCADE,
  content    TEXT NOT NULL,
  status     TEXT NOT NULL DEFAULT 'pending' CHECK (status IN ('pending', 'approved', 'rejected')),
  created_at TIMESTAMPTZ NOT NULL DEFAULT now(),
  updated_at TIMESTAMPTZ NOT NULL DEFAULT now()
);

-- Médias
CREATE TABLE media (
  id          UUID PRIMARY KEY DEFAULT uuid_generate_v4(),
  filename    TEXT NOT NULL,
  url         TEXT NOT NULL,
  mime_type   TEXT NOT NULL,
  size_bytes  INTEGER NOT NULL,
  uploaded_by UUID NOT NULL REFERENCES users(id) ON DELETE RESTRICT,
  created_at  TIMESTAMPTZ NOT NULL DEFAULT now()
);
```

---

## Index recommandés

```sql
CREATE INDEX idx_posts_author    ON posts(author_id);
CREATE INDEX idx_posts_category  ON posts(category_id);
CREATE INDEX idx_posts_status    ON posts(status);
CREATE INDEX idx_posts_slug      ON posts(slug);
CREATE INDEX idx_comments_post   ON comments(post_id);
CREATE INDEX idx_comments_status ON comments(status);
```

---

## Trigger updated_at automatique

```sql
CREATE OR REPLACE FUNCTION set_updated_at()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_users_updated_at
  BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_posts_updated_at
  BEFORE UPDATE ON posts
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();

CREATE TRIGGER trg_comments_updated_at
  BEFORE UPDATE ON comments
  FOR EACH ROW EXECUTE FUNCTION set_updated_at();
```

---

## Tables & rôles

| Table | Lecture | Écriture | Notes |
|-------|---------|----------|-------|
| users | admin | admin | Pas d'exposition directe via API publique |
| posts | tous (published) | author, admin | Filtrer par `status = 'published'` en public |
| categories | tous | admin | |
| tags | tous | author, admin | |
| comments | tous (approved) | reader+ | Modération avant affichage |
| media | tous | author, admin | |

---

## Stack associée

- **ORM :** Prisma ou Drizzle ORM (TypeScript-first)
- **Hébergement BDD :** Supabase / Neon / Railway
- **Migrations :** Prisma Migrate ou `drizzle-kit`

## Liens
- [[Architecture/index|Architecture globale]]
- [[Specs/index|Spécifications]]
