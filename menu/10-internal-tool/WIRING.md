# Wiring

Scene: https://ai-builder-course.com/scenes/internal-tool (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The pages: the login, the members table, a form to change one, the change log | The staff member's browser, drawn by the server |
| Kitchen | Logs a person in, reads members, saves a change together with its reason | Your laptop now. A server on Vercel once it is online |
| Storeroom | Tables for members, payments, the staff list, the change log and one row that says which place this is, in the schema `vela_club` | Supabase. Your test project. Live is a second project, opened only on purpose |
| Bouncer | Row rules: staff may read and add and change members and payments, read the log. Nobody else reads anything | Inside the storeroom |
| Log keeper | Writes one line for every change to members or payments, and refuses a change with no reason. Nobody can edit or delete a line | Inside the storeroom |
| Login | Checks an e-mail and a password, hands the kitchen a token with the e-mail inside it | Supabase's login, with accounts made by hand by the owner. No sign-up page |

## What goes where

1. A staff member logs in. The kitchen keeps the token in a cookie the page's code can't read.
2. Each call to the storeroom carries that token. The bouncer reads the e-mail from it and checks it against the staff list. Being logged in is not enough: someone with an account who isn't on the list sees nothing.
3. A change goes from the form to the kitchen to the storeroom, with the reason. The log keeper, inside the storeroom, writes the line: the e-mail from the token as who, the clock as when, the reason as why, the row before and after. If the reason is missing, the change is refused and nothing is saved.
4. The change log page reads those lines. It writes none.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer protects the data |
| A staff member's token | A cookie in their browser | Only between their browser and the kitchen |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test |
| Secret key (`service_role`) | Nowhere in this app | Never. It walks past the bouncer, so the app doesn't have it |
| Live read-only login | A file outside this folder, see `LIVE.md` | Never. Opened only when you say "use live for this" |
| Live writing login | Not stored. Pasted for one change, then removed | Never |

## What leaves the laptop

The members' names, e-mails and plans go to Supabase, and staff see them. The sample data is made up. Real members' data belongs to live only, and it never goes into a conversation with Claude longer than the question needs.

## Places

Laptop (your `.env` points at the test project), preview (a copy online, still the test project), live (a second project, with its own staff list and its own place row saying "live"). Claude says which one it is in, and reads the place row before any work on data.
