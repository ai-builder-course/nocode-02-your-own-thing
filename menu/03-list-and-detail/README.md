# Rueda Bikes

A bike rental, made up. A list of bikes, a page for each one, and a form that asks for a bike on some days. The data lives in Supabase, in its own schema, behind row rules.

It is a start, not a finished shop. Day 4 of the course begins here.

## Its shape

A full app: a page, a small kitchen on the server that talks to the data, and a storeroom with two tables, `bikes` and `rentals`. A rental points to a bike by number. The database keeps the pointer true.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, and where the keys are.
2. `DONT-TOUCH.md`, what the app depends on.
3. `MUST-BE-TRUE.md`, the sentences a proof checks.

## First message

> PLAN the tables for [your business] on paper first. Tables point, they don't copy. Show me the drawing before you build.

Claude reads the files and does the rest. You never type a command.

## What is made up

The shop, the bikes, the prices and the two sample rentals. No real people.
