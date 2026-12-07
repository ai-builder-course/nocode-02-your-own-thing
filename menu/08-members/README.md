# Elm Street Repair Cafe

A repair cafe's booking page, made up. Volunteers help people fix broken things on Saturday mornings. Members log in and book a repair session. Staff see every booking and add sessions. A visitor can look at the calendar and nothing else.

It is booking with login and roles. Day 13 of the course begins here.

## Its shape

A full app: a page, a small kitchen on the server that talks to the data, a login that Supabase keeps, and a storeroom with three tables: `profiles` (who is a member, who is staff), `slots` (the sessions) and `bookings`. The bouncer, the row rules, decides who may do what. `PERMISSIONS.md` is that decision as a table, and every cell of it is tried by a proof.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, and where the keys are.
2. `PERMISSIONS.md`, who may do what, cell by cell.
3. `DATA-MAP.md`, what the app keeps about people, where and why.
4. `DONT-TOUCH.md`, what the app depends on.
5. `MUST-BE-TRUE.md`, the sentences a proof checks.

## First message

> Read PERMISSIONS.md. PLAN the roles for [your business] as sentences. Don't build until I say every cell is right.

Claude reads the files and does the rest. You never type a command.

## What is made up

The cafe, its sessions, three people (Ana and Ben, members, and Sam, staff) and their three bookings. No real people. The three accounts only exist on the test project.
