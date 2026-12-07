# Wiring

Scene: https://ai-builder-course.com/scenes/folder-helper (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Button | A file you double-click. Starts the helper and shows its answer in a window | Your laptop |
| Helper | Reads the folder, decides a pile for each file, moves files in the copy, writes the log | Your laptop |
| Rules | A short list: which words or file types go to which pile | Your laptop, a file you can read |
| Settings | Names the one folder the helper may open | Your laptop, a file you can read |
| The original folder | Your files. The helper only reads it | Your laptop |
| The copy | A copy of the folder made once. The sorting happens here | Your laptop |
| Move log | One line per move: when, from, to, why | Your laptop |
| Pile for a person | Files the rules can't place, or place two ways, or empty ones | Inside the copy |

## What goes where

1. The button starts the helper. The helper reads the settings and opens that one folder.
2. Dry run: it shows each file and where it would go. Nothing changes.
3. You press Enter. The helper copies the folder (only the first time) and moves files inside the copy. Each move is one line in the log.
4. Run again: it sorts the copy, finds everything already in place, and moves nothing.
5. A file whose name is taken in a pile gets a number added. Nothing is overwritten. Nothing is deleted.

## Keys

None. The helper uses no key and no network.

## What leaves the laptop

Nothing. If a local model is added later (Ollama), it runs on the same laptop and only suggests a pile for a doubtful file. A person decides.

## Places

Laptop only. There is no preview and no live. Claude works on the made-up sample folder. The student's own folder is for the student, with Claude closed (day 7, second challenge).
