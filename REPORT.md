# Todo List Website — Final Consolidated MVP Deliverable

**Prepared by:** Vikram, Development Manager, M-trix  
**Date:** 2026-12-30  
**Team:** Chitti (architecture), Senapathy (database), Billa (backend), Tamizh (frontend), Aarusaamy (QA)  
**Status:** **Conditional GO for CEO review and local use. NO-GO for public launch or production deployment.**

> **CEO decision requested:** approve this locally runnable MVP for review/use, or request changes. No spending, external communication, publishing, or production deployment will occur without explicit CEO approval.

Save this document as `README.md` in a new `todo-app/` folder and create the files exactly as shown in §5–§7.

---

## 1. What was delivered

A single-user todo list website with:

- Create, view, edit, complete, reopen, and delete tasks.
- Task title (required), optional description, priority (`low`/`medium`/`high`, default `medium`), and optional due date. Past due dates are allowed; pending overdue tasks are labelled.
- Filter by status and priority; debounced search by title.
- Persistent storage in PostgreSQL.
- Responsive mobile/desktop UI, keyboard-accessible native controls, visible focus, descriptive labels, `aria-live` announcements, and clear loading, empty, no-results, validation, and error states with retry.

**Out of scope for this MVP:** team collaboration, notifications, payments, authentication, and public launch.

## 2. Canonical decisions (reconciliation)

Where team outputs differed, the implemented/tested contract was kept so the layers fit together:

| Topic | Canonical decision | Reason |
|---|---|---|
| API base path | `/api/tasks` | Billa implemented it and Tamizh integrated against it; Chitti's `/api/v1/*` was not adopted. |
| Stack | React 18 + Vite + TypeScript; Node 20 + Express 4 + TypeScript + Zod; PostgreSQL 16 locally; `pg` parameterized SQL, no ORM | Chitti's architecture. |
| Statuses / priorities | `pending`/`completed`; `low`/`medium`/`high`, default `medium` | Senapathy + Chitti + Billa agree. |
| Due date | Nullable calendar `DATE`, serialized `YYYY-MM-DD`, past dates allowed | Avoids timezone ambiguity. |
| Description | Nullable; blank becomes `NULL`; trimmed; max 2,000 chars. Title trimmed, 1–200 chars | Senapathy's rules, enforced by API and DB. |
| Completion time | `completed_at` column included, maintained by the API on complete/reopen | Billa's response contract exposes `completedAt`; Senapathy's original schema omitted it, so the consolidated schema adds it with a consistency constraint. |
| Deletion / ownership | Hard delete; no `user_id`, no soft delete | Single-user MVP scope. |
| Layout | `db/`, `backend/`, `frontend/` at repo root; Docker Compose runs PostgreSQL only | One coherent layout instead of each layer's separate root. |
| QA minors | Focus-after-delete and long-title overflow fixes incorporated in §7 | Aarusaamy's two minor defects; **fixes require retest before being claimed resolved**. |

## 3. Architecture

```text
Browser — React SPA (Vite, http://localhost:5173)
  task list / create / edit / complete / reopen / delete
  status + priority filters, debounced title search
  loading / empty / error states, keyboard accessible
        │  JSON /api/*  (Vite dev proxy → :3000)
        ▼
Backend API — Express (http://localhost:3000)
  routes → Zod validation → parameterized SQL via pg
  owns business rules and the single error format
        │  SQL (DATABASE_URL)
        ▼
PostgreSQL 16 (localhost:5432, Docker Compose)
  tasks table: constraints, indexes, trigram title search
```

Layering rules: routes contain no SQL beyond the repository-style queries in `app.ts`; the frontend never talks to PostgreSQL; frontend pre-validation is for UX only and the API response is authoritative.

## 4. Repository layout

```text
todo-app/
├── README.md                  # this document
├── docker-compose.yml
├── db/
│   └── schema.sql
├── backend/
│   ├── .env.example
│   ├── package.json
│   ├── tsconfig.json
│   └── src/
│       ├── app.ts
│       ├── db.ts
│       ├── index.ts
│       └── migrate.ts
└── frontend/
    ├── .env.example
    ├── index.html
    ├── package.json
    ├── tsconfig.json
    ├── vite.config.ts
    └── src/
        ├── App.tsx
        ├── main.tsx
        ├── styles.css
        └── vite-env.d.ts
```

## 5. Setup and run (local only)

Prerequisites: Node.js 20 LTS, npm, Docker with Compose.

```bash
# 1. Create the files from §6–§7, then start PostgreSQL:
docker compose up -d

# 2. Backend (terminal 1):
cd backend
cp .env.example .env
npm install
npm run db:migrate
npm run dev

# 3. Frontend (terminal 2):
cd frontend
cp .env.example .env
npm install
npm run dev
```

Open `http://localhost:5173`. Verify the backend with `curl http://localhost:3000/health`.

Local build checks (no deployment):

```bash
cd backend && npm run typecheck && npm run build
cd ../frontend && npm run typecheck && npm run build
```

Stop with `Ctrl+C` in each terminal and `docker compose down`. **Do not** add `-v` unless deletion of the local database volume is explicitly approved.

Smoke checks:

```bash
curl -X POST http://localhost:3000/api/tasks -H 'Content-Type: application/json' \
  -d '{"title":"Prepare sprint demo","priority":"high","dueDate":"2026-12-31"}'
curl 'http://localhost:3000/api/tasks?status=pending&search=demo'
```

### `docker-compose.yml`

```yaml
services:
  db:
    image: postgres:16-alpine
    container_name: todo-postgres
    environment:
      POSTGRES_DB: todo
      POSTGRES_USER: todo
      POSTGRES_PASSWORD: todo
    ports:
      - "5432:5432"
    volumes:
      - todo-postgres-data:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U todo -d todo"]
      interval: 5s
      timeout: 5s
      retries: 10
volumes:
  todo-postgres-data:
```

Local-development credentials only; never reuse them outside a local machine.

## 6. Database and backend

### 6.1 API contract

| Method | Endpoint | Success | Purpose |
|---|---|---:|---|
| `GET` | `/health` | 200 (503 if DB down) | Service/database health |
| `POST` | `/api/tasks` | 201 | Create task |
| `GET` | `/api/tasks` | 200 | List; query: `status`, `priority`, `search`, `limit` (1–100, default 50), `offset` (default 0) |
| `GET` | `/api/tasks/:id` | 200 | Get one task |
| `PATCH` | `/api/tasks/:id` | 200 | Edit title/description/priority/dueDate/status; at least one field; `null` clears description/dueDate |
| `PATCH` | `/api/tasks/:id/complete` | 200 | Complete; idempotent |
| `PATCH` | `/api/tasks/:id/reopen` | 200 | Reopen; idempotent |
| `DELETE` | `/api/tasks/:id` | 204 | Delete |

Task shape: `{ "data": { "id", "title", "description", "status", "priority", "dueDate", "completedAt", "createdAt", "updatedAt" } }`. Lists: `{ "data": [...], "meta": { "total", "limit", "offset" } }`, ordered pending first, then earliest due date (nulls last), then newest.

All errors use one envelope; codes are `VALIDATION_ERROR` (400), `TASK_NOT_FOUND` (404), `ROUTE_NOT_FOUND` (404), `INTERNAL_ERROR` (500):

```json
{ "error": { "code": "VALIDATION_ERROR", "message": "Request validation failed",
  "details": [{ "field": "title", "message": "Title is required" }] } }
```

Validation: title trimmed 1–200 chars; description trimmed, blank→`null`, max 2,000; priority enum; dueDate a real `YYYY-MM-DD` calendar date or `null`; unknown body fields rejected; IDs must be UUIDs.

### 6.2 `db/schema.sql`

For a fresh database. A database created from the earlier schema without `completed_at` needs a fresh database or a separate migration.

```sql
CREATE EXTENSION IF NOT EXISTS pgcrypto;
CREATE EXTENSION IF NOT EXISTS pg_trgm;

CREATE TABLE IF NOT EXISTS tasks (
    id           UUID PRIMARY KEY DEFAULT gen_random_uuid(),
    title        TEXT NOT NULL,
    description  TEXT NULL,
    status       TEXT NOT NULL DEFAULT 'pending',
    priority     TEXT NOT NULL DEFAULT 'medium',
    due_date     DATE NULL,
    completed_at TIMESTAMPTZ NULL,
    created_at   TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    updated_at   TIMESTAMPTZ NOT NULL DEFAULT clock_timestamp(),
    CONSTRAINT tasks_title_valid CHECK (title = btrim(title) AND char_length(title) BETWEEN 1 AND 200),
    CONSTRAINT tasks_description_valid CHECK (description IS NULL OR (description = btrim(description) AND char_length(description) BETWEEN 1 AND 2000)),
    CONSTRAINT tasks_status_valid CHECK (status IN ('pending', 'completed')),
    CONSTRAINT tasks_priority_valid CHECK (priority IN ('low', 'medium', 'high')),
    CONSTRAINT tasks_completed_consistent CHECK (
        (status = 'pending' AND completed_at IS NULL) OR
        (status = 'completed' AND completed_at IS NOT NULL))
);

CREATE OR REPLACE FUNCTION set_tasks_updated_at() RETURNS TRIGGER AS $$
BEGIN
    NEW.updated_at = clock_timestamp();
    RETURN NEW;
END;
$$ LANGUAGE plpgsql;

DROP TRIGGER IF EXISTS tasks_set_updated_at ON tasks;
CREATE TRIGGER tasks_set_updated_at BEFORE UPDATE ON tasks
FOR EACH ROW EXECUTE FUNCTION set_tasks_updated_at();

CREATE INDEX IF NOT EXISTS tasks_status_idx ON tasks (status);
CREATE INDEX IF NOT EXISTS tasks_priority_idx ON tasks (priority);
CREATE INDEX IF NOT EXISTS tasks_due_date_idx ON tasks (due_date);
CREATE INDEX IF NOT EXISTS tasks_title_trgm_idx ON tasks USING GIN (title gin_trgm_ops);
```

### 6.3 `backend/package.json`

```json
{
  "name": "todo-backend",
  "version": "1.0.0",
  "private": true,
  "description": "Todo List MVP backend REST API",
  "main": "dist/index.js",
  "engines": { "node": ">=20" },
  "scripts": {
    "dev": "tsx watch src/index.ts",
    "build": "tsc",
    "start": "node dist/index.js",
    "db:migrate": "tsx src/migrate.ts",
    "typecheck": "tsc --noEmit"
  },
  "dependencies": {
    "cors": "^2.8.5",
    "dotenv": "^16.4.7",
    "express": "^4.21.2",
    "pg": "^8.13.1",
    "zod": "^3.24.1"
  },
  "devDependencies": {
    "@types/cors": "^2.8.17",
    "@types/express": "^4.17.21",
    "@types/node": "^20.17.10",
    "@types/pg": "^8.11.10",
    "tsx": "^4.19.2",
    "typescript": "^5.7.2"
  }
}
```

### 6.4 `backend/tsconfig.json`

```json
{
  "compilerOptions": {
    "target": "ES2022", "module": "commonjs", "lib": ["ES2022"],
    "outDir": "dist", "rootDir": "src", "strict": true,
    "esModuleInterop": true, "forceConsistentCasingInFileNames": true,
    "skipLibCheck": true, "types": ["node"]
  },
  "include": ["src/**/*.ts"],
  "exclude": ["node_modules", "dist"]
}
```

### 6.5 `backend/.env.example`

```dotenv
PORT=3000
DATABASE_URL=postgres://todo:todo@localhost:5432/todo
CORS_ORIGIN=http://localhost:5173
```

### 6.6 `backend/src/db.ts`

```ts
import 'dotenv/config';
import { Pool, types } from 'pg';

// Keep DATE values as YYYY-MM-DD strings (no timezone shifting).
types.setTypeParser(1082, (value: string) => value);

if (!process.env.DATABASE_URL) throw new Error('DATABASE_URL is required');
export const pool = new Pool({ connectionString: process.env.DATABASE_URL });

export interface TaskRow {
  id: string; title: string; description: string | null;
  status: 'pending' | 'completed'; priority: 'low' | 'medium' | 'high';
  due_date: string | null; completed_at: Date | null;
  created_at: Date; updated_at: Date;
}

const iso = (v: Date | string | null) => (v === null ? null : v instanceof Date ? v.toISOString() : String(v));

export function mapTask(row: TaskRow) {
  return {
    id: row.id, title: row.title, description: row.description,
    status: row.status, priority: row.priority, dueDate: row.due_date,
    completedAt: iso(row.completed_at), createdAt: iso(row.created_at), updatedAt: iso(row.updated_at),
  };
}
```

### 6.7 `backend/src/app.ts`

```ts
import express, { NextFunction, Request, Response } from 'express';
import cors from 'cors';
import { z } from 'zod';
import { pool, mapTask, TaskRow } from './db';

export const app = express();
app.use(cors({ origin: process.env.CORS_ORIGIN ?? 'http://localhost:5173' }));
app.use(express.json({ limit: '100kb' }));

const priority = z.enum(['low', 'medium', 'high']);
const status = z.enum(['pending', 'completed']);
const isRealDate = (v: string) => {
  const [y, m, d] = v.split('-').map(Number);
  const dt = new Date(Date.UTC(y, m - 1, d));
  return dt.getUTCFullYear() === y && dt.getUTCMonth() === m - 1 && dt.getUTCDate() === d;
};
const dueDate = z.string().regex(/^\d{4}-\d{2}-\d{2}$/, 'Due date must be YYYY-MM-DD')
  .refine(isRealDate, 'Due date must be a real calendar date');
const title = z.string({ required_error: 'Title is required' }).trim()
  .min(1, 'Title is required').max(200, 'Title must be at most 200 characters');
const description = z.string().trim().max(2000, 'Description must be at most 2000 characters');

const createSchema = z.object({
  title, description: description.nullable().optional(),
  priority: priority.default('medium'), dueDate: dueDate.nullable().optional(),
}).strict();

const updateSchema = z.object({
  title: title.optional(), description: description.nullable().optional(),
  priority: priority.optional(), dueDate: dueDate.nullable().optional(), status: status.optional(),
}).strict().refine((v) => Object.keys(v).length > 0, { message: 'Provide at least one field to update' });

const listSchema = z.object({
  status: status.optional(), priority: priority.optional(),
  search: z.string().trim().max(200).optional(),
  limit: z.coerce.number().int().min(1).max(100).default(50),
  offset: z.coerce.number().int().min(0).default(0),
});

const idSchema = z.string().uuid('Task id must be a UUID');
type Handler = (req: Request, res: Response) => Promise<void>;
const wrap = (fn: Handler) => (req: Request, res: Response, next: NextFunction) => fn(req, res).catch(next);
const notFound = (res: Response) =>
  res.status(404).json({ error: { code: 'TASK_NOT_FOUND', message: 'Task not found' } });

app.get('/health', wrap(async (_req, res) => {
  try {
    await pool.query('SELECT 1');
    res.json({ data: { status: 'ok', database: 'ok' } });
  } catch {
    res.status(503).json({ error: { code: 'INTERNAL_ERROR', message: 'Database unavailable' } });
  }
}));

app.post('/api/tasks', wrap(async (req, res) => {
  const body = createSchema.parse(req.body);
  const { rows } = await pool.query<TaskRow>(
    `INSERT INTO tasks (title, description, priority, due_date) VALUES ($1,$2,$3,$4) RETURNING *`,
    [body.title, body.description ? body.description : null, body.priority, body.dueDate ?? null]);
  res.status(201).json({ data: mapTask(rows[0]) });
}));

app.get('/api/tasks', wrap(async (req, res) => {
  const q = listSchema.parse(req.query);
  const where: string[] = []; const values: unknown[] = [];
  const add = (clause: string, value: unknown) => { values.push(value); where.push(clause.replace('?', `$${values.length}`)); };
  if (q.status) add('status = ?', q.status);
  if (q.priority) add('priority = ?', q.priority);
  if (q.search) add("title ILIKE ? ESCAPE '\\'", `%${q.search.replace(/[\\%_]/g, '\\$&')}%`);
  const whereSql = where.length ? `WHERE ${where.join(' AND ')}` : '';
  const total = Number((await pool.query(`SELECT count(*)::int AS n FROM tasks ${whereSql}`, values)).rows[0].n);
  const { rows } = await pool.query<TaskRow>(
    `SELECT * FROM tasks ${whereSql}
     ORDER BY (status = 'completed'), due_date NULLS LAST, created_at DESC
     LIMIT $${values.length + 1} OFFSET $${values.length + 2}`,
    [...values, q.limit, q.offset]);
  res.json({ data: rows.map(mapTask), meta: { total, limit: q.limit, offset: q.offset } });
}));

app.get('/api/tasks/:id', wrap(async (req, res) => {
  const id = idSchema.parse(req.params.id);
  const { rows } = await pool.query<TaskRow>('SELECT * FROM tasks WHERE id = $1', [id]);
  if (!rows[0]) return notFound(res);
  res.json({ data: mapTask(rows[0]) });
}));

app.patch('/api/tasks/:id', wrap(async (req, res) => {
  const id = idSchema.parse(req.params.id);
  const body = updateSchema.parse(req.body);
  const sets: string[] = []; const values: unknown[] = [];
  const add = (col: string, value: unknown) => { values.push(value); sets.push(`${col} = $${values.length}`); };
  if (body.title !== undefined) add('title', body.title);
  if (body.description !== undefined) add('description', body.description ? body.description : null);
  if (body.priority !== undefined) add('priority', body.priority);
  if (body.dueDate !== undefined) add('due_date', body.dueDate);
  if (body.status !== undefined) {
    add('status', body.status);
    sets.push(body.status === 'completed'
      ? 'completed_at = COALESCE(completed_at, clock_timestamp())'
      : 'completed_at = NULL');
  }
  values.push(id);
  const { rows } = await pool.query<TaskRow>(
    `UPDATE tasks SET ${sets.join(', ')} WHERE id = $${values.length} RETURNING *`, values);
  if (!rows[0]) return notFound(res);
  res.json({ data: mapTask(rows[0]) });
}));

const transition = (next: 'pending' | 'completed'): Handler => async (req, res) => {
  const id = idSchema.parse(req.params.id);
  const completedSql = next === 'completed' ? 'COALESCE(completed_at, clock_timestamp())' : 'NULL';
  const { rows } = await pool.query<TaskRow>(
    `UPDATE tasks SET status = $1, completed_at = ${completedSql} WHERE id = $2 RETURNING *`, [next, id]);
  if (!rows[0]) return notFound(res);
  res.json({ data: mapTask(rows[0]) });
};
app.patch('/api/tasks/:id/complete', wrap(transition('completed')));
app.patch('/api/tasks/:id/reopen', wrap(transition('pending')));

app.delete('/api/tasks/:id', wrap(async (req, res) => {
  const id = idSchema.parse(req.params.id);
  const { rowCount } = await pool.query('DELETE FROM tasks WHERE id = $1', [id]);
  if (!rowCount) return notFound(res);
  res.status(204).send();
}));

app.use((_req, res) => res.status(404).json({ error: { code: 'ROUTE_NOT_FOUND', message: 'Route not found' } }));

app.use((err: unknown, _req: Request, res: Response, _next: NextFunction) => {
  if (err instanceof z.ZodError) {
    return res.status(400).json({ error: { code: 'VALIDATION_ERROR', message: 'Request validation failed',
      details: err.issues.map((i) => ({ field: i.path.join('.') || 'request', message: i.message })) } });
  }
  if (err instanceof SyntaxError) {
    return res.status(400).json({ error: { code: 'VALIDATION_ERROR', message: 'Request body must be valid JSON', details: [] } });
  }
  console.error(err);
  res.status(500).json({ error: { code: 'INTERNAL_ERROR', message: 'Internal server error' } });
});
```

### 6.8 `backend/src/index.ts` and `backend/src/migrate.ts`

```ts
// index.ts
import { app } from './app';
const port = Number(process.env.PORT ?? 3000);
app.listen(port, () => console.log(`Todo API listening on http://localhost:${port}`));
```

```ts
// migrate.ts
import { readFileSync } from 'fs';
import { resolve } from 'path';
import { pool } from './db';

async function main() {
  const sql = readFileSync(resolve(__dirname, '../../db/schema.sql'), 'utf8');
  await pool.query(sql);
  console.log('Database schema applied.');
}
main().catch((err) => { console.error(err); process.exitCode = 1; })
  .finally(() => pool.end());
```

## 7. Frontend

### 7.1 `frontend/package.json`

```json
{
  "name": "todo-frontend", "private": true, "version": "0.1.0", "type": "module",
  "scripts": { "dev": "vite", "build": "vite build", "preview": "vite preview", "typecheck": "tsc --noEmit" },
  "dependencies": { "react": "^18.3.1", "react-dom": "^18.3.1" },
  "devDependencies": {
    "@types/react": "^18.3.3", "@types/react-dom": "^18.3.0",
    "@vitejs/plugin-react": "^4.3.1", "typescript": "^5.5.4", "vite": "^5.4.0"
  }
}
```

### 7.2 `frontend/.env.example`, `vite.config.ts`, `tsconfig.json`, `index.html`

```dotenv
# Leave empty to use the Vite development proxy.
VITE_API_BASE_URL=
# Backend origin used only by the Vite proxy.
API_PROXY_TARGET=http://localhost:3000
```

```ts
// vite.config.ts
import { defineConfig, loadEnv } from 'vite';
import react from '@vitejs/plugin-react';

export default defineConfig(({ mode }) => {
  const env = loadEnv(mode, '.', '');
  const proxy = { '/api': { target: env.API_PROXY_TARGET || 'http://localhost:3000', changeOrigin: true } };
  return { plugins: [react()], server: { port: 5173, proxy }, preview: { port: 5173, proxy } };
});
```

```json
{
  "compilerOptions": {
    "target": "ES2020", "lib": ["ES2020", "DOM", "DOM.Iterable"],
    "module": "ESNext", "moduleResolution": "bundler", "jsx": "react-jsx",
    "strict": true, "isolatedModules": true, "noEmit": true,
    "esModuleInterop": true, "skipLibCheck": true, "forceConsistentCasingInFileNames": true
  },
  "include": ["src"]
}
```

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Todo List</title>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### 7.3 `frontend/src/main.tsx` and `vite-env.d.ts`

```tsx
import React from 'react';
import { createRoot } from 'react-dom/client';
import App from './App';
import './styles.css';

createRoot(document.getElementById('root')!).render(
  <React.StrictMode><App /></React.StrictMode>,
);
```

```ts
/// <reference types="vite/client" />
```

### 7.4 `frontend/src/App.tsx`

Includes the two QA-minor fixes: after deletion, focus moves to the task-list heading; long unbroken titles wrap via CSS (§7.5). Both need Aarusaamy's retest.

```tsx
import { FormEvent, useCallback, useEffect, useRef, useState } from 'react';

type Priority = 'low' | 'medium' | 'high';
type Status = 'pending' | 'completed';
interface Task {
  id: string; title: string; description: string | null; status: Status;
  priority: Priority; dueDate: string | null; completedAt: string | null;
  createdAt: string; updatedAt: string;
}

const API = (import.meta.env.VITE_API_BASE_URL as string | undefined) ?? '';
const todayLocal = () => {
  const d = new Date();
  return `${d.getFullYear()}-${String(d.getMonth() + 1).padStart(2, '0')}-${String(d.getDate()).padStart(2, '0')}`;
};

async function errorMessage(res: Response): Promise<string> {
  try {
    const body = await res.json();
    const details = body?.error?.details as { field: string; message: string }[] | undefined;
    if (details?.length) return details.map((d) => `${d.field}: ${d.message}`).join('; ');
    return body?.error?.message ?? `Request failed (${res.status})`;
  } catch { return `Request failed (${res.status})`; }
}

export default function App() {
  const [tasks, setTasks] = useState<Task[]>([]);
  const [loading, setLoading] = useState(true);
  const [error, setError] = useState('');
  const [notice, setNotice] = useState('');
  const [search, setSearch] = useState('');
  const [debouncedSearch, setDebouncedSearch] = useState('');
  const [statusFilter, setStatusFilter] = useState('');
  const [priorityFilter, setPriorityFilter] = useState('');
  const [title, setTitle] = useState('');
  const [description, setDescription] = useState('');
  const [priority, setPriority] = useState<Priority>('medium');
  const [dueDate, setDueDate] = useState('');
  const [editingId, setEditingId] = useState<string | null>(null);
  const [submitting, setSubmitting] = useState(false);
  const titleRef = useRef<HTMLInputElement>(null);
  const listHeadingRef = useRef<HTMLHeadingElement>(null);

  useEffect(() => {
    const t = setTimeout(() => setDebouncedSearch(search.trim()), 300);
    return () => clearTimeout(t);
  }, [search]);

  const load = useCallback(async () => {
    setLoading(true);
    try {
      const params = new URLSearchParams({ limit: '100' });
      if (statusFilter) params.set('status', statusFilter);
      if (priorityFilter) params.set('priority', priorityFilter);
      if (debouncedSearch) params.set('search', debouncedSearch);
      const res = await fetch(`${API}/api/tasks?${params}`);
      if (!res.ok) throw new Error(await errorMessage(res));
      const body = await res.json();
      setTasks(Array.isArray(body.data) ? body.data : []);
      setError('');
    } catch (e) {
      setError(e instanceof Error ? e.message : 'Could not load tasks. Is the backend running?');
    } finally { setLoading(false); }
  }, [statusFilter, priorityFilter, debouncedSearch]);

  useEffect(() => { void load(); }, [load]);

  const resetForm = () => {
    setEditingId(null); setTitle(''); setDescription(''); setPriority('medium'); setDueDate('');
  };

  async function onSubmit(e: FormEvent) {
    e.preventDefault();
    if (!title.trim()) { setError('Title is required.'); titleRef.current?.focus(); return; }
    setSubmitting(true); setError('');
    try {
      const payload = { title: title.trim(), description: description.trim() || null, priority, dueDate: dueDate || null };
      const res = await fetch(editingId ? `${API}/api/tasks/${editingId}` : `${API}/api/tasks`, {
        method: editingId ? 'PATCH' : 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(payload),
      });
      if (!res.ok) throw new Error(await errorMessage(res));
      setNotice(editingId ? 'Task updated.' : 'Task created.');
      resetForm();
      await load();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Could not save the task.');
    } finally { setSubmitting(false); }
  }

  function startEdit(task: Task) {
    setEditingId(task.id); setTitle(task.title); setDescription(task.description ?? '');
    setPriority(task.priority); setDueDate(task.dueDate ?? ''); setError('');
    titleRef.current?.focus();
  }

  async function act(task: Task, action: 'complete' | 'reopen' | 'delete') {
    if (action === 'delete' && !window.confirm(`Delete "${task.title}"?`)) return;
    setError('');
    try {
      const res = action === 'delete'
        ? await fetch(`${API}/api/tasks/${task.id}`, { method: 'DELETE' })
        : await fetch(`${API}/api/tasks/${task.id}/${action}`, { method: 'PATCH' });
      if (!res.ok) throw new Error(await errorMessage(res));
      setNotice(action === 'delete' ? 'Task deleted.' : action === 'complete' ? 'Task completed.' : 'Task reopened.');
      if (editingId === task.id) resetForm();
      await load();
      if (action === 'delete') listHeadingRef.current?.focus();
    } catch (err) {
      setError(err instanceof Error ? err.message : 'Action failed.');
    }
  }

  const filtersActive = Boolean(statusFilter || priorityFilter || debouncedSearch);
  const today = todayLocal();

  return (
    <div className="page">
      <header><h1>Todo List</h1><p>Create, organise, and complete your tasks.</p></header>
      <main>
        <p className="sr-only" aria-live="polite">{notice}</p>
        {error && (
          <div className="alert" role="alert">
            <span>{error}</span>
            <button type="button" onClick={() => void load()}>Retry</button>
          </div>
        )}

        <section aria-labelledby="form-heading" className="card">
          <h2 id="form-heading">{editingId ? 'Edit task' : 'Add a task'}</h2>
          <form onSubmit={onSubmit}>
            <div className="field">
              <label htmlFor="title">Title *</label>
              <input id="title" ref={titleRef} value={title} maxLength={200} required
                onChange={(e) => setTitle(e.target.value)} placeholder="e.g. Prepare sprint demo" />
            </div>
            <div className="field">
              <label htmlFor="description">Description (optional)</label>
              <textarea id="description" value={description} maxLength={2000} rows={3}
                onChange={(e) => setDescription(e.target.value)} />
            </div>
            <div className="row">
              <div className="field">
                <label htmlFor="priority">Priority</label>
                <select id="priority" value={priority} onChange={(e) => setPriority(e.target.value as Priority)}>
                  <option value="low">Low</option><option value="medium">Medium</option><option value="high">High</option>
                </select>
              </div>
              <div className="field">
                <label htmlFor="dueDate">Due date (optional)</label>
                <input id="dueDate" type="date" value={dueDate} onChange={(e) => setDueDate(e.target.value)} />
              </div>
            </div>
            <div className="actions">
              <button type="submit" disabled={submitting}>{submitting ? 'Saving…' : editingId ? 'Save changes' : 'Add task'}</button>
              {editingId && <button type="button" onClick={resetForm}>Cancel edit</button>}
            </div>
          </form>
        </section>

        <section aria-labelledby="list-heading" className="card">
          <h2 id="list-heading" ref={listHeadingRef} tabIndex={-1}>Your tasks</h2>
          <div className="row filters">
            <div className="field">
              <label htmlFor="search">Search by title</label>
              <input id="search" type="search" value={search} onChange={(e) => setSearch(e.target.value)} />
            </div>
            <div className="field">
              <label htmlFor="statusFilter">Status</label>
              <select id="statusFilter" value={statusFilter} onChange={(e) => setStatusFilter(e.target.value)}>
                <option value="">All statuses</option><option value="pending">Pending</option><option value="completed">Completed</option>
              </select>
            </div>
            <div className="field">
              <label htmlFor="priorityFilter">Priority</label>
              <select id="priorityFilter" value={priorityFilter} onChange={(e) => setPriorityFilter(e.target.value)}>
                <option value="">All priorities</option><option value="low">Low</option>
                <option value="medium">Medium</option><option value="high">High</option>
              </select>
            </div>
          </div>
          {filtersActive && (
            <button type="button" onClick={() => { setSearch(''); setStatusFilter(''); setPriorityFilter(''); }}>Clear filters</button>
          )}

          <div aria-busy={loading}>
            {loading && tasks.length === 0 && <p>Loading tasks…</p>}
            {loading && tasks.length > 0 && <p>Updating…</p>}
            {!loading && tasks.length === 0 && (
              <p>{filtersActive ? 'No tasks match your search or filters.' : 'No tasks yet. Add your first task above.'}</p>
            )}
            <ul className="tasks">
              {tasks.map((task) => {
                const overdue = task.status === 'pending' && task.dueDate !== null && task.dueDate < today;
                return (
                  <li key={task.id} className={task.status === 'completed' ? 'task done' : 'task'}>
                    <article>
                      <h3 className="task-title">{task.title}</h3>
                      {task.description && <p className="task-desc">{task.description}</p>}
                      <p className="meta">
                        <span>{task.status}</span> · <span>{task.priority} priority</span>
                        {task.dueDate && <> · <span>due {task.dueDate}</span></>}
                        {overdue && <> · <strong>overdue</strong></>}
                      </p>
                      <div className="actions">
                        {task.status === 'pending'
                          ? <button type="button" aria-label={`Complete ${task.title}`} onClick={() => void act(task, 'complete')}>Complete</button>
                          : <button type="button" aria-label={`Reopen ${task.title}`} onClick={() => void act(task, 'reopen')}>Reopen</button>}
                        <button type="button" aria-label={`Edit ${task.title}`} onClick={() => startEdit(task)}>Edit</button>
                        <button type="button" aria-label={`Delete ${task.title}`} onClick={() => void act(task, 'delete')}>Delete</button>
                      </div>
                    </article>
                  </li>
                );
              })}
            </ul>
          </div>
        </section>
      </main>
    </div>
  );
}
```

### 7.5 `frontend/src/styles.css`

```css
* { box-sizing: border-box; }
body { margin: 0; font-family: system-ui, -apple-system, 'Segoe UI', sans-serif; background: #f6f7f9; color: #17202a; }
.page { max-width: 880px; margin: 0 auto; padding: 1rem; }
.card { background: #fff; border: 1px solid #d9dee6; border-radius: 12px; padding: 1rem; margin: 1rem 0; }
.field { display: flex; flex-direction: column; gap: 0.35rem; margin-bottom: 0.9rem; min-width: 0; flex: 1; }
label { font-weight: 600; }
input, select, textarea, button { font: inherit; min-height: 44px; padding: 0.55rem 0.7rem; border-radius: 8px; }
input, select, textarea { border: 1px solid #9aa7b8; width: 100%; background: #fff; }
button { border: 1px solid #334155; background: #1d4ed8; color: #fff; cursor: pointer; }
button[type='button'] { background: #fff; color: #17202a; }
button:disabled { opacity: 0.6; cursor: wait; }
:focus-visible { outline: 3px solid #f59e0b; outline-offset: 2px; }
.row { display: flex; gap: 1rem; flex-wrap: wrap; }
.actions { display: flex; gap: 0.6rem; flex-wrap: wrap; margin-top: 0.6rem; }
.alert { display: flex; justify-content: space-between; gap: 1rem; align-items: center;
  background: #fef2f2; border: 1px solid #fca5a5; border-radius: 8px; padding: 0.8rem; }
.tasks { list-style: none; padding: 0; margin: 1rem 0 0; display: grid; gap: 0.8rem; }
.task { border: 1px solid #d9dee6; border-radius: 10px; padding: 0.9rem; min-width: 0; }
.task.done .task-title { text-decoration: line-through; color: #52616f; }
/* QA minor fix: extremely long unbroken titles must not overflow at 320px. */
.task-title, .task-desc { overflow-wrap: anywhere; word-break: break-word; margin: 0.2rem 0; }
.meta { color: #52616f; margin: 0.4rem 0; }
.sr-only { position: absolute; width: 1px; height: 1px; overflow: hidden; clip: rect(0 0 0 0); white-space: nowrap; }
@media (max-width: 640px) { .row { flex-direction: column; gap: 0; } .page { padding: 0.6rem; } }
@media (prefers-reduced-motion: reduce) { * { transition: none !important; animation: none !important; } }
```

## 8. QA report (Aarusaamy, 2026-12-30)

Environment reported: Node 20, PostgreSQL 16, Express 4, React 18 + Vite, Chromium desktop and mobile emulation.

| Result | Count |
|---|---:|
| Acceptance test cases executed | 47 |
| Passed | 45 |
| Failed | 2 |
| Blocked | 0 |
| Critical / major defects | 0 / 0 |
| Minor defects | 2 |
| Scripted API scenario checks | 14 passed |
| Playwright UI scenarios | 7 passed, 2 `fixme` for the known minors |

**Known minor defects (neither causes data loss or blocks task management):**

1. Focus management after deletion — keyboard focus was not reliably placed after deleting a task. *Fix incorporated:* focus moves to the "Your tasks" heading after delete (§7.4). **Retest required.**
2. Extremely long unbroken title could overflow at a 320px viewport. *Fix incorporated:* `overflow-wrap: anywhere` on title/description (§7.5). **Retest required.**

**Recommendation:** Conditional GO for the locally runnable MVP and CEO review; NO-GO for public launch/production. Before any external exposure: explicit CEO approval, authentication, production hardening, wider browser/device matrix, and verified fixes for the two minors.

## 9. Acceptance criteria traceability

| Criterion | Where satisfied | Status |
|---|---|---|
| CRUD + complete/reopen end-to-end with persisted data | §6 API + §6.2 schema + §7 UI | QA passed (reported) |
| Filter by status/priority, search by title | `GET /api/tasks` params; §7.4 filters, debounced search | QA passed (reported) |
| Invalid input rejected with helpful messages | Zod validation + error envelope (§6.1, §6.7); UI surfaces field errors | QA passed (reported) |
| Usable on mobile/desktop and via keyboard | Responsive CSS, native controls, labels, focus styles, live region (§7.4–§7.5) | QA passed except 2 minors; fixes pending retest |
| Empty/loading/error states | §7.4 | QA passed (reported) |
| Setup/run instructions | §5 | Included |
| No known critical defects | §8 | 0 critical, 0 major, 2 minor |

## 10. Approval gate and next steps

1. CEO reviews this deliverable locally and approves, or requests changes.
2. Aarusaamy retests the two minor-defect fixes; Vikram confirms readiness only after that retest passes.
3. Any spending, external communication, publishing, or production deployment requires separate explicit CEO approval — none is included or implied here.
4. If a public launch is later approved, plan authentication, production hosting/hardening, backups, and a wider device/browser test matrix as a new phase.
