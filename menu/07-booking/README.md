# Corte Fino

A barber's booking page, made up. A calendar of times, a page for each time, and a form that books it. One rule sits in the database and not in the page: a time can be booked once. The data lives in Supabase, in its own schema, behind row rules.

It is a start, not a finished shop. Day 12 of the course begins here.

## Its shape

A full app: a page, a small kitchen on the server that talks to the data, and a storeroom with two tables, `slots` and `bookings`. A booking points to a time by number. The storeroom keeps one rule: no two bookings for the same time. There is one storeroom for test and another for live, built from the same migration files. Only `.env` says which one the app is talking to.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, and where the keys are.
2. `DONT-TOUCH.md`, what the app depends on.
3. `MUST-BE-TRUE.md`, the sentences a proof checks.
4. `SPEC.md`, what this app is for and what it will never do.

## First message

> Grill me on this booking app before you plan anything. Then write the spec with a won't list longer than the rest.

Claude reads the files and does the rest. You never type a command.

## What is made up

The barber, the street, the prices and the three sample bookings. No real people.
