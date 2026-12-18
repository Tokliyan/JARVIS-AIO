# JARVIS AIO — Next Build

**Nightly RoadMap Build: start with `nightrun/ROADMAP_BUILD.md`.** It is the
full procedure: read the queue through the app (not the Supabase anon key),
retry a failed call once, build, report, and write the "Last check" note
below. Only real code changes belong here. This repo can't build physical
hardware.

This file holds the **current state only**. Each night replaces "Last check"
instead of adding to it. Past nights are in git history.

## Last check — 18 Dec 2026: BLIND

- Roadmap queue: FAILED twice: attempt 1 HTTP 503: no error text; attempt 2
  HTTP 503: no error text.
- Last successful queue read: 18 Dec 2026 (the earlier run the same day; this
  run never reached the app).
- Built: nothing — the roadmap couldn't be read and nothing was queued in this
  file, so there was no work to do.
- Daily Status report: FAILED twice: attempt 1 HTTP 503: no error text;
  attempt 2 HTTP 503: no error text. Daily Status and the Kindle will show a
  gap for this date, so this note is the only record of the run.
- What it means: the app on Render answered every call with 503, so the
  roadmap's real state is unknown tonight; the repo itself is healthy.
- Fix: Check Render's logs for jarvis-aio.
- Health: npm run build ok, npm test 95/95, NIGHT_RUN_TOKEN set.

## Queued

Nothing queued in this file. Roadmap items come from the queue API (below);
add a line here only for work that isn't on the roadmap.

## Built — waiting on you to run the SQL

Everything except one optional file has been run (001, 002, 003, 005 and 006
all confirmed live).

- **Studyboy doc numbers (optional)** →
  `pending-sql/004_aio_studyboy_doc_numbers.sql`. Still not run as of the
  21 Nov check (`aio_studyboy_docs.doc_number` returned `42703` then; the night
  run has no way to re-check this itself). It gives each Studyboy doc
  a stable `doc_number`, so "open doc 3" means the same doc even after an
  earlier one is deleted. The Kindle already numbers docs in upload order
  without it.

## Roadmap access

The routine reads the roadmap through the app, never with its own database
key:

- `GET  /api/nightrun/queue` → every roadmap item that isn't `done`.
  `?project=ambient` narrows it.
- `POST /api/nightrun/queue` → `{ project_id, title, status }` marks an item
  `in_progress` or `done` (the title must match exactly).
- `POST /api/nightrun/report` → the end-of-run report shown on Daily Status →
  Night run and on the Kindle.

All three need `Authorization: Bearer $NIGHT_RUN_TOKEN`, with the same value
set in Render → Environment and in the routine's environment. An error from
any of them is a failed check, never "nothing queued". The direct Supabase
read with the anon key always returns `[]` under RLS and isn't a fallback.

## Not for this repo — tracked on the Ambient Intelligence Supabase roadmap

- Mechanic hardware: Tiny VU Speaker, Smart Satellite V2, Cyber Clock V2,
  Pocket AI Assistant, ceiling camera + projector, E-ink dashboard, MQTT hub.
