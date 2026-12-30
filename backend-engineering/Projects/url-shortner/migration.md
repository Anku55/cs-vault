

# URL Shortener — Phase 8: Database Migrations

**Scope:** Work completed in this chat only.

## 1. Objective

Convert the existing SQL schema file into a proper, version-controlled database migration system using `golang-migrate`.

The goal was to:
- Create separate UP and DOWN migration files.
- Apply migrations using the CLI.
- Test migration execution and rollback.
- Verify the resulting PostgreSQL schema.
- Commit and push the migration changes.

---

## 2. Migration file creation

Initially, the project had:

```text
migrations/
└── 001_create_urls.sql
```

Its contents were:

```sql
CREATE TABLE urls (
    short_code TEXT PRIMARY KEY,
    original_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

We converted this into the standard migration structure.

Created using:

```powershell
& "C:\Users\hp\go\bin\migrate.exe" create -ext sql -dir migrations -seq -digits 6 create_urls
```

The resulting migration files were renamed to:

```text
migrations/
├── 000001_create_urls.up.sql
└── 000001_create_urls.down.sql
```

The old `001_create_urls.sql` file was deleted.

### UP migration

File: `000001_create_urls.up.sql`

```sql
CREATE TABLE urls (
    short_code TEXT PRIMARY KEY,
    original_url TEXT NOT NULL,
    created_at TIMESTAMPTZ NOT NULL DEFAULT NOW()
);
```

Purpose: Create the `urls` table.

### DOWN migration

File: `000001_create_urls.down.sql`

```sql
DROP TABLE urls;
```

Purpose: Reverse the table creation.

### What we learned

- UP migrations apply schema changes.
- DOWN migrations reverse schema changes.
- Migration versions provide a consistent execution order.
- The six-digit naming convention makes future migrations easier to organize.

---

## 3. Migration database setup

We created a dedicated PostgreSQL database for migration testing:

```sql
CREATE DATABASE url_shortener_migration_test;
```

### Why a separate database?

We wanted to test schema creation and destructive rollback operations without experimenting on the application's other databases.

This is an important database safety practice.

### Connection string configuration

We configured the migration database URL in PowerShell.

```powershell
$encodedPassword = [uri]::EscapeDataString("YOUR_REAL_PASSWORD")

$env:MIGRATION_DATABASE_URL = "postgres://postgres:$encodedPassword@localhost:5432/url_shortener_migration_test?sslmode=disable"
```

### What we learned

**URL encoding:** Database passwords may contain reserved URL characters. These need encoding when included in a connection string.

**Environment variable scope:** Setting an environment variable inside `psql` does not configure the parent PowerShell session.

The migration command must receive the environment variable from PowerShell.

Never commit real credentials to Git.

---

## 4. Running the migration

We executed:

```powershell
& "C:\Users\hp\go\bin\migrate.exe" `
  -source "file://migrations" `
  -database $env:MIGRATION_DATABASE_URL up
```

Successful output:

```text
1/u create_urls
```

This confirmed that the migration ran successfully.

### Why use the full executable path?

PowerShell had a command-name collision:

- The intended executable was Go's `migrate.exe`.
- PowerShell was resolving `migrate` to a Tomcat `migrate.bat`.

Using the full path ensured that the correct migration tool was executed.

### Why `file://migrations`?

We encountered a Windows path parsing issue with the relative Windows-style path.

Using forward slashes in the file URL resolved it.

---

## 5. Testing migration behavior

We tested three important scenarios.

### Test 1: Apply migration

```powershell
& "C:\Users\hp\go\bin\migrate.exe" -source "file://migrations" -database $env:MIGRATION_DATABASE_URL up
```

Result:

```text
1/u create_urls
```

The table was created.

### Test 2: Run migration again

Result:

```text
no change
```

This confirmed that the migration tool recognized the migration as already applied.

### Test 3: Roll back migration

```powershell
& "C:\Users\hp\go\bin\migrate.exe" -source "file://migrations" -database $env:MIGRATION_DATABASE_URL down 1
```

Result:

```text
1/d create_urls
```

The `urls` table was removed.

We then applied the migration again and confirmed that the table was recreated.

### What we learned

- Migrations are version-aware.
- Re-running `up` does not recreate an already-applied migration.
- DOWN migrations reverse schema changes.
- Migration rollback should be tested against an isolated database.
- Schema changes should be managed through migration files rather than manual production modifications.

---

## 6. Verifying PostgreSQL schema

We did not rely only on the migration command's success message. We inspected the actual database.

### Check tables

```sql
\dt
```

After applying the migration, the database contained:

```text
schema_migrations
urls
```

### Inspect the URL table

```sql
\d urls
```

The table contained:

| Column | Type | Constraint |
|---|---|---|
| short_code | text | PRIMARY KEY |
| original_url | text | NOT NULL |
| created_at | timestamptz | NOT NULL, DEFAULT NOW() |

### Inspect migration tracking

```sql
SELECT * FROM schema_migrations;
```

After applying:

```text
version = 1
dirty = false
```

After rolling back the only migration, the tracking table contained zero version rows.

### Inspect constraints

```sql
SELECT conname, contype
FROM pg_constraint
WHERE conrelid = 'urls'::regclass;
```

Observed:

```text
urls_short_code_not_null   | n
urls_original_url_not_null | n
urls_created_at_not_null   | n
urls_pkey                  | p
```

### Inspect indexes

```sql
SELECT indexname, indexdef
FROM pg_indexes
WHERE tablename = 'urls';
```

Observed:

```text
urls_pkey |
CREATE UNIQUE INDEX urls_pkey
ON public.urls USING btree (short_code)
```

### Architectural decision: no additional index

We confirmed that PostgreSQL had already created an index for the primary key.

Since our main lookup is based on `short_code`, an additional index on that column would be redundant.

We therefore did not add an unnecessary index.

---

## 7. Migration design decisions

| Decision | Reason |
|---|---|
| Use `golang-migrate` | Dedicated migration management |
| Separate UP and DOWN files | Explicit forward and reverse changes |
| Use six-digit versions | Consistent migration ordering |
| Keep table name `urls` | Preserve the existing schema name |
| Use `short_code` as primary key | Guarantee uniqueness and support lookups |
| Use `TIMESTAMPTZ` | Store timestamp information with timezone semantics |
| Use `DEFAULT NOW()` | Automatically populate creation timestamp |
| Use isolated migration database | Protect other databases during testing |
| Avoid redundant indexes | Primary key already provides an index |

### Rule for future migrations

Once a migration has been applied, do not casually edit it.

For future schema changes, create a new migration version.

Example:

```text
000002_add_expires_at.up.sql
000002_add_expires_at.down.sql
```

---

## 8. Git workflow and issues

We prepared the migration changes for a Git commit.

### Initial status

Git showed:

- `DEVELOPMENT.md` staged for deletion.
- Old `migrations/001_create_urls.sql` deleted.
- New migration files untracked.

The deletion of `DEVELOPMENT.md` was intentional.

### Git pager issue

The `git diff` command opened the Git pager.

We learned to exit using:

```text
q
```

We also used:

```powershell
git --no-pager diff
```

to avoid the pager.

### Accidental root-level file

An accidental file was created at:

```text
000001_create_urls.up.sql
```

It contained pasted Git diff output rather than SQL.

We identified the problem using:

```powershell
Get-Content .\000001_create_urls.up.sql
```

We removed the accidental file:

```powershell
Remove-Item .\000001_create_urls.up.sql
```

Then staged the intended changes again:

```powershell
git add -A
```

### Final staged changes

We verified:

```powershell
git status
git diff --cached --check
git diff --cached --stat
```

The final staged changes were:

```text
DEVELOPMENT.md                         | deleted
migrations/000001_create_urls.down.sql | added
migrations/001_create_urls.sql         | renamed to 000001_create_urls.up.sql
```

There were no whitespace errors reported by `git diff --cached --check`.

The LF/CRLF warning was a Windows line-ending warning, not a SQL syntax error.

### Commit and push

We completed the commit and push.

The intended commit message was:

```text
Add versioned database migrations
```

---

# 9. What you should study more

These are the concepts directly related to the work completed in this chat.

| Priority | Topic | What to understand |
|---|---|---|
| High | Database migrations | Versioning, UP/DOWN, migration history |
| High | PostgreSQL constraints | Primary key, NOT NULL, uniqueness |
| High | PostgreSQL indexes | B-tree indexes and index usage |
| High | SQL schema design | Column types, defaults, constraints |
| High | Connection strings | URL encoding and environment variables |
| Medium | PostgreSQL system tables | `pg_constraint`, `pg_indexes` |
| Medium | Transactional DDL | How PostgreSQL handles schema changes |
| Medium | Migration failure handling | Dirty state and recovery |
| Medium | Git staging | Working tree versus staging area |
| Medium | Windows PATH | Executable resolution and command collisions |

## Important concepts to understand deeply

### A. Migration versioning

Be able to explain:

1. How does the migration tool know which migration was applied?
2. What does the `schema_migrations` table store?
3. What does `dirty = false` mean?
4. What happens when a migration fails?
5. Why should applied migration files not be modified?

### B. Database indexing

Be able to explain:

1. What is a B-tree?
2. Why does a primary key create an index?
3. Why is an index useful for lookups?
4. Why do indexes slow down some writes?
5. When would a composite index be useful?

### C. Migration safety

Understand:

1. Why should destructive migrations be tested?
2. Why should production migrations be backed up and reviewed?
3. Why can a DOWN migration be dangerous?
4. Why should application deployment and schema migration be coordinated?

---

# 10. Hands-on practice assignments

Do these yourself before moving forward.

## Assignment 1 — Migration lifecycle

On your isolated migration test database:

- Apply the migration.
- Check the migration version.
- Roll back the migration.
- Check the table list.
- Apply it again.
- Verify the final schema.

Do not just run commands. Explain what changes in PostgreSQL after each step.

## Assignment 2 — Add a new migration

Create a second migration:

```text
000002_add_expires_at.up.sql
000002_add_expires_at.down.sql
```

UP:

```sql
ALTER TABLE urls
ADD COLUMN expires_at TIMESTAMPTZ;
```

DOWN:

```sql
ALTER TABLE urls
DROP COLUMN expires_at;
```

Test the forward and reverse migrations on the isolated database.

## Assignment 3 — Understand the index

Run:

```sql
EXPLAIN ANALYZE
SELECT original_url
FROM urls
WHERE short_code = 'abc123';
```

Observe the query plan.

Remember: a sequential scan can be appropriate for a tiny table. Do not conclude that an index is unused or defective based on one small test.

## Assignment 4 — Migration failure

Study what happens when a migration fails partway through.

Understand:

- Dirty migration state.
- Migration recovery.
- Why blindly forcing a version is dangerous.
- How to inspect the database before recovery.

Use only your isolated test database.

## Assignment 5 — Git practice

Practice:

```powershell
git status
git diff
git diff --cached
git diff --cached --check
git diff --cached --stat
```

Be able to explain what each command shows.

---

# 11. Completion checklist

- [x] Created versioned UP migration.
- [x] Created versioned DOWN migration.
- [x] Removed old unversioned migration file.
- [x] Created isolated migration test database.
- [x] Configured migration database URL.
- [x] Executed UP migration.
- [x] Tested repeated UP execution.
- [x] Tested DOWN migration.
- [x] Reapplied migration.
- [x] Verified PostgreSQL table structure.
- [x] Verified migration tracking state.
- [x] Verified primary key and constraints.
- [x] Verified primary-key index.
- [x] Removed accidental root-level file.
- [x] Reviewed staged Git changes.
- [x] Committed and pushed changes.

---

# 12. Final learning outcome

The main engineering lesson from this phase is that database schema changes need a controlled lifecycle.

We moved from a standalone SQL file to a versioned migration workflow that can:

1. Apply schema changes.
2. Track applied versions.
3. Reverse changes in a controlled test environment.
4. Verify the resulting database structure.
5. Be shared through Git with the rest of the project.


