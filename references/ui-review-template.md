# UI-REVIEW.md template

Copy the file template below to the **root of a consuming repository** as `UI-REVIEW.md`
and fill every section. `review/ui-reviewer.md` reads it to bring the UI up and walk it as a
user. Without it, the UI reviewer can only review the code statically and reports the
file's absence as a nit.

Never write a secret (password, token, API key) in this file. The file is committed; say
where the reviewer gets the value instead.

```markdown
# UI review

## Bring the UI up

- Command: `make ui-dev` (run from the repo root)
- Ready when: the command prints `Listening on http://localhost:5173`
- Safe environments for review: local and preview deployments only. Never production.

## URLs

- App: http://localhost:5173
- Login: http://localhost:5173/login

## Test credentials

- User: read `UI_REVIEW_USER` and `UI_REVIEW_PASSWORD` from the environment.
  Locally, run `make seed-review-user` to create that user and print where it is stored.
- Never paste the values into review reports or screenshots.

## Critical flows

The reviewer walks these on every review, even when the change is backend-only, plus any
other flow the change plausibly affects. Keep the list short: only the flows whose breakage
would hurt users or the business most. A flow that ends in an irreversible action (a real
payment, an e-mail to a real person) is walked only up to the point the "safe" line below
allows.

1. Sign in with the test user and reach the dashboard.
2. Pay for an order with the test card and see the confirmation.
3. <one line per flow a user must always be able to finish>

Irreversible actions that ARE safe in the review environment: <none, or list them>.

## Viewports

- Desktop: 1440x900
- Mobile: 390x844
```
