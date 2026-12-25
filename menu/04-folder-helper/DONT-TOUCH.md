# Don't touch

Claude changes these only after you say "yes, change X", and says what breaks first.

- **The copy step.** The helper sorts a copy and only ever reads the original. Without the copy, a mistake in the rules moves your real files.
- **The move log.** One line per move, written as it happens. It is how a run is undone and how you check what happened.
- **No deleting.** Nothing in the helper removes a file or a folder. Not "just the empty ones", not "just the duplicates". Duplicates go to the pile for a person.
- **Never overwrite.** A file whose name is taken gets a number added.
- **The dry run comes first.** The helper's default is to show and change nothing.
- **The line that keeps it out of other folders.** The helper opens only the folder named in `settings.json`, and refuses a home folder, a whole disk, or a folder that contains the helper itself. Claude does not open any other folder of yours while working on it.
- **The button.** The Mac and Windows buttons ask before they sort. Do not make them sort without asking.
- **`proofs/`, `CLAUDE.md` and `.gitignore`.**
