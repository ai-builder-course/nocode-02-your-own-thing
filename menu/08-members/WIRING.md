# Wiring

Scene: https://ai-builder-course.com/scenes/members (placeholder, the address is set when the course site is published)

## Parts and where each one runs

| Part | What it does | Runs on |
| --- | --- | --- |
| Dining room | The pages: the calendar, a session, My bookings, Staff, Log in | The visitor's browser, drawn by the server |
| Kitchen | Logs people in, reads the sessions, saves and cancels bookings. Carries the visitor's login to the storeroom on every call | Your laptop now. A server on Vercel once it is online |
| Front desk (login) | Checks the email and password, hands back a pass that says who the person is | Supabase's own login service. Not written by this app |
| Storeroom | Three tables, `profiles`, `slots` and `bookings`, in the schema `repair_cafe` | Supabase. Your test project while you build |
| Bouncer | Row rules on every table. Reads the pass to learn who is asking, then decides: see, add, change, delete | Inside the storeroom |
| The one rule | A session can be booked once | Inside the storeroom, on `bookings` |

## What goes where

- A person logs in. The kitchen asks the front desk, gets a pass, and keeps it in a cookie the page's own code can't read.
- Every later call to the storeroom carries the **publishable key** and the **pass**. The bouncer reads the pass, knows who is asking, and applies `PERMISSIONS.md`. A visitor has no pass and gets the visitor column.
- A person's `profiles` row has the same number as their login. The row holds their role. The bouncer reads the role from the row, never from the page and never from what the person says.
- Nobody can write a role through the app: not a member for themselves, not staff for others. Staff are made by the cafe, in the table view, on purpose.

## Keys

| Key | Where it lives | Leaves the laptop? |
| --- | --- | --- |
| Publishable key | `.env`, then the host's settings | Yes, in the page's code. It is made to be public. The bouncer is what protects the data |
| The pass (login token) | A cookie in the visitor's browser, set by the kitchen | It goes to the storeroom with each call. It expires on its own |
| `PROOF_PASSWORD` | `.env`, test project only | Never. The password of three made-up test accounts, used by the proofs. Claude makes the accounts with `npm run accounts`, after the migrations and before the sample data |
| Scoped token (`SUPABASE_ACCESS_TOKEN`) | `.env`, test project only | Never. Only Claude uses it, to change the tables on test and to make the test accounts |
| Secret key (`service_role`) | Nowhere in this app | Never. It walks past the bouncer, so the app doesn't have it |

## What leaves the laptop

Emails, names and what members are bringing go to Supabase. Nothing else. See `DATA-MAP.md`.

## Places

Laptop (your `.env` points at the test project), preview (a copy online, still the test project), live (only on purpose). Claude says which one it is in.
