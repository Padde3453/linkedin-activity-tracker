# LinkedIn Activity Tracker

Mobile-first LinkedIn sales tracker built for a single Hetzner server that runs both the Next.js app and PostgreSQL. Daily summaries sync to Notion without depending on Supabase or any third-party database host.

## Architecture

- Frontend: Next.js App Router with React 19 and TypeScript
- Styling: Tailwind CSS v4
- App backend: Next.js API routes
- Database: local PostgreSQL on the same Hetzner server
- Scheduler: Linux cron on the same server
- External sync target: Notion API

This setup is intentionally optimized for:

- same server for app and database
- simplest deployment
- lowest monthly cost
- small internal usage

## What the app does

- Shows today’s date in `TIMEZONE`
- Autosaves a daily integer field for new connection requests
- Logs each counter tap as one event row
- Calculates totals from raw events
- Supports undo by soft-deleting the latest event
- Stores per-day sync state in PostgreSQL
- Syncs the daily summary to one Notion page per date
- Retries older `not_synced` or `failed` days automatically

## Project structure

```text
linkedin-activity-tracker/
├── db/migrations/001_initial_schema.sql
├── deploy/
│   ├── cron/linkedin-activity-tracker
│   └── systemd/linkedin-activity-tracker.service
├── scripts/sync-daily-summary.mjs
├── src/
│   ├── app/
│   │   └── api/
│   ├── components/
│   └── lib/
└── .env.example
```

## Environment variables

Copy `.env.example` to `.env.local` for local development and to `/opt/linkedin-activity-tracker/.env` on Hetzner.

```bash
DATABASE_URL=postgresql://postgres:postgres@127.0.0.1:5432/linkedin_activity_tracker
NOTION_API_KEY=secret_xxx
NOTION_DATABASE_ID=your-notion-database-id
TIMEZONE=Europe/Berlin
APP_URL=http://127.0.0.1:3000
CRON_SECRET=change-me
```

What each variable does:

- `DATABASE_URL`: PostgreSQL connection string for the local database
- `NOTION_API_KEY`: private internal integration token
- `NOTION_DATABASE_ID`: the Notion database container ID
- `TIMEZONE`: local business timezone for date boundaries
- `APP_URL`: base URL used by the local cron sync script
- `CRON_SECRET`: shared secret used by the protected cron API route

## Local development

1. Install dependencies:

   ```bash
   npm install
   ```

2. Create the Postgres database locally:

   ```bash
   createdb linkedin_activity_tracker
   ```

3. Apply the migration:

   ```bash
   psql "$DATABASE_URL" -f db/migrations/001_initial_schema.sql
   ```

4. Create `.env.local`.
5. Start the app:

   ```bash
   npm run dev
   ```

6. Open `http://localhost:3000`.

## PostgreSQL setup on Hetzner

This project assumes PostgreSQL runs on the same server as the app.

### Install PostgreSQL

Example for Ubuntu/Debian:

```bash
sudo apt update
sudo apt install -y postgresql postgresql-contrib
```

### Create the database

```bash
sudo -u postgres psql
```

Then run:

```sql
create database linkedin_activity_tracker;
create user linkedin_tracker with encrypted password 'change-this-password';
grant all privileges on database linkedin_activity_tracker to linkedin_tracker;
```

Apply the schema:

```bash
psql "postgresql://linkedin_tracker:change-this-password@127.0.0.1:5432/linkedin_activity_tracker" \
  -f /opt/linkedin-activity-tracker/db/migrations/001_initial_schema.sql
```

Use that same connection string in `DATABASE_URL`.

## Database model

### `activity_events`

- Stores one row per counter tap
- Uses `deleted_at` for undo
- Keeps `synced_to_notion` for successful sync tracking

### `daily_notes`

- One row per date
- Stores the text area content
- Upserts by `local_date`

### `daily_summaries`

- One row per date
- Stores daily rollup values
- Tracks `notion_page_id`, `sync_status`, `sync_error`, and sync timestamps

### Trigger behavior

Triggers automatically mark a date as `not_synced` whenever:

- a counter event is inserted
- an event is soft-deleted by undo
- the notes field is inserted or updated

That means late edits never silently remain marked as synced.

## API routes

- `GET /api/tracker?date=YYYY-MM-DD`: load current tracker snapshot
- `POST /api/tracker/note`: autosave notes
- `POST /api/tracker/actions`: log one counter event
- `POST /api/tracker/undo`: soft-delete the latest active event
- `POST /api/cron/sync-daily-summary`: protected cron endpoint for nightly sync and retries

## Notion setup

Create a Notion database and share it with your internal integration.

Required property names:

- Title: keep Notion’s default title property
- `Date`
- `New LinkedIn Connection Requests Sent`
- `Initial Message Sent`
- `Follow-up Message Sent`
- `Meeting Booked`
- `Meeting Taken`
- `Phone Call Made`
- `Sync Status`

Recommended property types:

- `Date`: Date
- `New LinkedIn Connection Requests Sent`: Rich text
- the five counters: Number
- `Sync Status`: Status, Select, or Rich text

Important:

- `NOTION_DATABASE_ID` should be the database container ID.
- The app resolves the first data source under that database using Notion’s current `2026-03-11` API model.
- The integration must have access to the database.

## Manual sync behavior

The manual button calls `POST /api/tracker/sync` with the selected date.

That route:

- aggregates non-deleted event rows for the date
- reads the note text from `daily_notes`
- upserts the matching `daily_summaries` row
- creates or updates the matching Notion page
- marks the related events as `synced_to_notion = true`
- records any sync failure in `daily_summaries.sync_error`

## Automatic daily sync on Hetzner

This replaces Supabase cron entirely.

### How it works

1. `scripts/sync-daily-summary.mjs` calls the protected internal route:

   ```text
   POST /api/cron/sync-daily-summary
   ```

2. The route checks `CRON_SECRET`.
3. It syncs yesterday in `TIMEZONE`.
4. It also retries older dates still marked `not_synced` or `failed`.

### Cron installation

Example cron file: [deploy/cron/linkedin-activity-tracker](/Users/patrickr/Documents/VS%20Code/linkedin-activity-tracker/deploy/cron/linkedin-activity-tracker)

Install it like this:

```bash
sudo cp deploy/cron/linkedin-activity-tracker /etc/cron.d/linkedin-activity-tracker
sudo chmod 644 /etc/cron.d/linkedin-activity-tracker
sudo systemctl restart cron
```

### Manual cron test

After the app is running:

```bash
cd /opt/linkedin-activity-tracker
APP_URL=http://127.0.0.1:3000 CRON_SECRET=change-me npm run db:sync
```

## Hetzner deployment

### 1. Copy the project

Clone the repo to:

```bash
/opt/linkedin-activity-tracker
```

### 2. Install Node dependencies

```bash
cd /opt/linkedin-activity-tracker
npm install
npm run build
```

### 3. Create the server env file

Example:

```bash
sudo nano /opt/linkedin-activity-tracker/.env
```

### 4. Install the systemd service

Use [deploy/systemd/linkedin-activity-tracker.service](/Users/patrickr/Documents/VS%20Code/linkedin-activity-tracker/deploy/systemd/linkedin-activity-tracker.service)

```bash
sudo cp deploy/systemd/linkedin-activity-tracker.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable linkedin-activity-tracker
sudo systemctl start linkedin-activity-tracker
```

Check status:

```bash
sudo systemctl status linkedin-activity-tracker
```

### 5. Reverse proxy

Put the Next.js server behind Nginx or Caddy and forward traffic to port `3000`.

## Duplicate prevention

Duplicate prevention works in two layers:

1. `daily_summaries.local_date` is unique, so only one canonical summary exists per day.
2. If `daily_summaries.notion_page_id` exists, the sync updates that page.
3. If the page ID is missing, the sync queries Notion for a page whose `Date` equals the same day.
4. Only if no existing page is found does it create a new page.

That makes reruns idempotent.

## Missed-entry prevention

Missed entries are prevented by the storage model:

1. Every counter tap is stored immediately in PostgreSQL.
2. The text area autosaves independently of the counters.
3. Undo is a soft delete, not a destructive removal.
4. Any change marks that date as `not_synced`.
5. The nightly cron retries missed or failed days automatically.
6. Nightly cron handles the Notion sync automatically; the UI stays focused on data entry.

## Verification checklist

1. Open the app on mobile.
2. Save note text and confirm a row appears in `daily_notes`.
3. Tap counters and confirm rows appear in `activity_events`.
4. Undo once and confirm only the latest event gets `deleted_at`.
5. Trigger the nightly sync route or cron script and confirm:
   - `daily_summaries` is updated
   - `notion_page_id` is stored
   - `sync_status = 'synced'`
6. Trigger the same day again and confirm the same Notion page is updated.
7. Break the Notion credentials intentionally and confirm `sync_status = 'failed'`.
8. Restore the credentials and rerun sync.
9. Confirm the nightly cron produces a log in `/var/log/linkedin-activity-tracker-sync.log`.

## Notes on scope

This is intentionally a clean MVP for a small internal workflow on one server. There is no auth layer yet. If you later expose it beyond a trusted internal environment, add authentication and restrict the tracker API routes.
