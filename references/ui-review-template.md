# UI-REVIEW.md template

Copy this file to the **root of a consuming repository** as `UI-REVIEW.md` and fill every
section. `review/ui-reviewer.md` reads it to bring the UI up and walk it as a user. Without
it, the UI reviewer can only review the code statically and reports the file's absence as a
nit.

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

1. Sign in, open the dashboard, check the main list loads.
2. Create an item, edit it, see the change in the list.
3. <one line per flow a user must always be able to finish>

Irreversible actions that ARE safe in the review environment: <none, or list them>.

## Viewports

- Desktop: 1440x900
- Mobile: 390x844
```
