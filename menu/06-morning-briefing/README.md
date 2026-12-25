# Lantern Theatre: morning briefing

A job for a small theatre, made up. Every morning, with no laptop switched on, it reads the messages that came in since yesterday, writes one line in a log for each, and sends one email to one person with what it found.

It is a start, not a finished product. Day 9 of the course begins here.

## Its shape

An automation: a job on GitHub, started every morning at 06:30 UTC by a clock in the test project that presses its button (a person can press it too), a source of messages (a made-up file for now), a log table in the storeroom, and one email through Resend. It has no page. It has keys of its own, kept in GitHub's Secrets, not on your laptop.

## Before you run the proofs

The proofs read the log with the test project's secret key. It lives in its own file, `.env.proof`, as `PROOF_READ_KEY=...`. Copy it from the test project's dashboard into that file yourself, never into the chat. Test project only, never the live one. The app and the job never read that file.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where, where the keys are, what leaves.
2. `DONT-TOUCH.md`, what the job depends on.
3. `MUST-BE-TRUE.md`, the sentences a proof checks.

## First message

> PLAN a briefing that reads [source] every morning and emails me what changed. Log first, email second. Never send to anyone else.

Claude reads the files and does the rest. You never type a command.

## What is made up

The theatre, the seven messages in the sample source and the people who wrote them. The email address is yours: you set it. Nobody else is ever written to.

## Good to know

A green run on GitHub only means the job did not crash. Whether it did the right thing is in the log table and in your inbox.
