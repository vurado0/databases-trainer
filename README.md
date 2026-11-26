# Databases Trainer · DB線 Lernbahnhof

Interactive learning page for **UAH Bases de Datos 2026/27 – Lab Test 2, Part 1**: PL/pgSQL, triggers, users/roles and privileges in PostgreSQL. The whole thing is one self-contained `index.html`.

Every chapter is a station on a Tokyo-style railway line:

| Station | Topic |
|---|---|
| DB01 | Overview: station = database, gate = trigger, IC card = role |
| DB02 | PL/pgSQL blocks, nested scope, `%ROWTYPE` / `%TYPE` / `RECORD` |
| DB03 | Loops (circle line), cursors, `RAISE` levels |
| DB04 | Triggers: two steps, BEFORE vs AFTER, ROW vs STATEMENT |
| DB05 | `NEW` / `OLD`, return values, `TG_*` variables (simulator) |
| DB06 | Examples: `emp_stamp`, NID check, audit log, `num_cars` |
| DB07 | Users vs group roles, INHERIT / NOINHERIT (role builder) |
| DB08 | `GRANT` / `REVOKE`, column privileges, `WITH GRANT OPTION`, `ALL TABLES` |
| DB09 | Testing access: `SET ROLE`, pgAdmin route |
| DB10 | Quiz + cheat sheet |

Features: German/English switch, synthesized sounds (Web Audio, toggle in the header), animations that respect `prefers-reduced-motion`, and allowed/denied states shown with symbols and patterns, not just colour.

## Use

Open `index.html` in a browser, or enable GitHub Pages (Settings → Pages → Deploy from branch `main`, folder `/`).

## Material

`material/` holds the source summary (Markdown + PDF) the page is based on: Laboratory Lesson 7 “Triggers, users and privileges” (Prof. Josefa Gómez), `triggers.txt` and Assignment Lesson 7.
