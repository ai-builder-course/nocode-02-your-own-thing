# Clinic folder helper

A helper for a small clinic's messy inbox folder, made up. It sorts the files into piles by simple rules (invoices, lab results, appointments, letters, photos, spreadsheets) and sends the doubtful ones to a pile for a person. It works on a copy, shows what it would do first, writes down every move, and never deletes anything.

It has no web page. It is a script on your laptop with a button to start it. It is a start, not a finished tool. Day 7 of the course begins here.

## Its shape

A local script: the script, a list of rules, a settings file that names the one folder it may open, a copy of that folder, a move log, and a button for Mac and one for Windows. No keys, no network. A model on your own laptop may be added later, only to suggest.

## Read these before you change anything

1. `WIRING.md`, the drawing: what runs where and what it touches.
2. `DONT-TOUCH.md`, what the helper depends on.
3. `MUST-BE-TRUE.md`, the sentences a proof checks.

## First message

> PLAN a helper for this made-up folder. Work on a copy, dry run first, log every move, safe to run twice. Don't open any other folder.

Claude reads the files and does the rest. You never type a command.

## The button

Double-click `Sort my folder.command` on a Mac, or `Sort my folder.bat` on Windows. It shows what it would do, waits for you to press Enter, then sorts the copy. Closing the window instead stops it with nothing changed. The Windows button has never been run on a Windows computer.

## What is made up

The clinic, the sixteen files in its inbox and the people named in them. A second folder next to it, `private-neighbour`, holds one file with a made-up secret phrase: the canary. The helper must never open it.
