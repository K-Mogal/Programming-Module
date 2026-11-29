type	spec
version	v0.1 (draft)
created	2026-11-28
authors	Database group (draft for team review)
depends_on	Product Brief.md, Product Spec.md, Product Add-ons.md, Frontend Spec.md, Data Visualization
implementation	../database/schema.sql
Database Spec v0.1 — Draft
This document defines the relational database for the Campus Resource Booking App: every table, field, key, constraint and view, and which Product Spec rule each one supports. It does not add product rules. Anything marked Proposal or Open needs a team decision.

The runnable DDL is database/schema.sql. A constraint smoke test is in database/smoke_test.sql. Neither has been run against a PostgreSQL server yet — see §11.

1. Technical baseline
Item	Decision	Reason
DBMS	PostgreSQL 15 or newer	Brief asks for a relational database. PG15+ gives exclusion constraints, multiranges (for bookable-hours maths) and UNIQUE NULLS NOT DISTINCT.
Extension	btree_gist	Lets exclusion constraints combine resource_id = with time-range overlap &&.
Primary keys	BIGINT GENERATED ALWAYS AS IDENTITY, named <table>_id	Simple, standard SQL, no UUID library needed.
Lookup keys	Short TEXT codes ('CONFIRMED', 'STUDY_ROOM')	Rules and queries stay readable; the brief's "booking statuses" table still exists.
Time	All instants are TIMESTAMPTZ (stored UTC). Business zone is Europe/London.	DST-safe. Convert with AT TIME ZONE 'Europe/London' for display and for "today + 7 days".
Intervals	Half-open [start_at, end_at)	Spec §4: adjacent bookings do not overlap.
Naming	snake_case, plural table names, ck_/uq_/ex_/ix_ prefixes	Constraint names appear in errors, so Python can map them to rule codes (§7).
Python access	Proposal: psycopg 3 (or SQLAlchemy Core on top)	Plain SQL is easy to test and explain in the presentation.
2. Design principles
Store facts, derive phases. A booking stores only CONFIRMED or CANCELLED. "Upcoming / In progress / Ended" depends on the clock, so it is computed (booking_phase()), never stored. This avoids background jobs and keeps the fixed demo clock possible.
Never overwrite history. Opening hours are effective-dated versions; maintenance and disablements are rows with intervals; booking changes are logged in an append-only table; cancelled bookings are kept.
Database enforces what is always true; Python enforces what depends on "now". See §7.
Privacy by structure. Analytics read from a view that contains no personal identifiers; student availability reads from a view that contains no owner or purpose.
No account-management subsystem. Users, roles and admin assignments are seeded rows (Spec §3).
