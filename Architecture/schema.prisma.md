---
date: 2026-05-14
tags: [architecture, prisma, bdd]
---

# Schéma Prisma

Fichier à placer dans `prisma/schema.prisma` à la racine du projet Next.js.

## Lié à
- [[Base de données|Schéma SQL PostgreSQL]]

---

```prisma
// prisma/schema.prisma

generator client {
  provider = "prisma-client-js"
}

datasource db {
  provider = "postgresql"
  url      = env("DATABASE_URL")
}

// ─── Enums ────────────────────────────────────────────────

enum Role {
  admin
  author
  reader
}

enum PostStatus {
  draft
  published
  archived
}

enum CommentStatus {
  pending
  approved
  rejected
}

// ─── Models ───────────────────────────────────────────────

model User {
  id        String   @id @default(uuid())
  email     String   @unique
  name      String
  role      Role     @default(reader)
  avatarUrl String?  @map("avatar_url")
  createdAt DateTime @default(now()) @map("created_at")
  updatedAt DateTime @updatedAt @map("updated_at")

  posts    Post[]
  comments Comment[]
  media    Media[]

  @@map("users")
}

model Category {
  id          String     @id @default(uuid())
  name        String
  slug        String     @unique
  description String?
  parentId    String?    @map("parent_id")
  createdAt   DateTime   @default(now()) @map("created_at")

  parent   Category?  @relation("Subcategories", fields: [parentId], references: [id])
  children Category[] @relation("Subcategories")
  posts    Post[]

  @@map("categories")
}

model Post {
  id          String     @id @default(uuid())
  title       String
  slug        String     @unique
  content     String     @default("")
  excerpt     String?
  status      PostStatus @default(draft)
  authorId    String     @map("author_id")
  categoryId  String?    @map("category_id")
  publishedAt DateTime?  @map("published_at")
  createdAt   DateTime   @default(now()) @map("created_at")
  updatedAt   DateTime   @updatedAt @map("updated_at")

  author   User      @relation(fields: [authorId], references: [id])
  category Category? @relation(fields: [categoryId], references: [id])
  tags     PostTag[]
  comments Comment[]

  @@map("posts")
}

model Tag {
  id        String    @id @default(uuid())
  name      String
  slug      String    @unique
  createdAt DateTime  @default(now()) @map("created_at")

  posts PostTag[]

  @@map("tags")
}

model PostTag {
  postId String @map("post_id")
  tagId  String @map("tag_id")

  post Post @relation(fields: [postId], references: [id], onDelete: Cascade)
  tag  Tag  @relation(fields: [tagId], references: [id], onDelete: Cascade)

  @@id([postId, tagId])
  @@map("post_tags")
}

model Comment {
  id        String        @id @default(uuid())
  postId    String        @map("post_id")
  userId    String        @map("user_id")
  parentId  String?       @map("parent_id")
  content   String
  status    CommentStatus @default(pending)
  createdAt DateTime      @default(now()) @map("created_at")
  updatedAt DateTime      @updatedAt @map("updated_at")

  post     Post      @relation(fields: [postId], references: [id], onDelete: Cascade)
  user     User      @relation(fields: [userId], references: [id], onDelete: Cascade)
  parent   Comment?  @relation("Replies", fields: [parentId], references: [id], onDelete: Cascade)
  replies  Comment[] @relation("Replies")

  @@map("comments")
}

model Media {
  id          String   @id @default(uuid())
  filename    String
  url         String
  mimeType    String   @map("mime_type")
  sizeBytes   Int      @map("size_bytes")
  uploadedBy  String   @map("uploaded_by")
  createdAt   DateTime @default(now()) @map("created_at")

  uploader User @relation(fields: [uploadedBy], references: [id])

  @@map("media")
}
```

---

## Commandes Prisma

```bash
# Installation
npm install prisma @prisma/client
npx prisma init

# Générer le client après modification du schéma
npx prisma generate

# Créer et appliquer une migration
npx prisma migrate dev --name init

# Visualiser la BDD dans le navigateur
npx prisma studio

# Pousser le schéma sans migration (dev rapide)
npx prisma db push
```

## Variable d'environnement

```env
# .env
DATABASE_URL="postgresql://user:password@localhost:5432/projetv0?schema=public"

# Exemple Supabase
DATABASE_URL="postgresql://postgres:[password]@db.[ref].supabase.co:5432/postgres"
```

## Exemple de requête typique

```ts
// Récupérer les articles publiés avec auteur et tags
const posts = await prisma.post.findMany({
  where: { status: 'published' },
  include: {
    author: { select: { name: true, avatarUrl: true } },
    category: true,
    tags: { include: { tag: true } },
  },
  orderBy: { publishedAt: 'desc' },
})
```
