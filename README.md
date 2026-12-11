# eng-standards

Shared, model-agnostic code-review rule library. Encodes review judgment so AI agents
catch issues at planning, implementation, and review time — before a human does.

Any rule additions or changes in general in this repo should be made after considering
the [`CONTRIBUTING.md`](CONTRIBUTING.md) file where the design rationale and maintenance
discipline lives.

## Layout

```
universal.yaml          # principles that bind to nothing — travel anywhere
packs/                  # bind to a language/paradigm — travel to any Go/Vue shop
  backend-go.yaml
  backend-ts.yaml
  frontend-vue.yaml     # (slice 2)
  database.yaml         # (slice 2)
  infra.yaml            # (slice 2)
  git.yaml              # (slice 2)
  pull_requests.yaml    # PR description / title / scope conventions
  llm-docs.yaml         # docs whose primary reader is an AI/LLM at runtime
  testing.yaml          # (slice 2)
  planning.yaml         # (slice 2)
orgs/                   # bind to a tool OR a house convention — do NOT travel
  empresa-digital.yaml  # one file per company; swap at a new job
review/
  reviewer.md           # adversarial reviewer prompt
scripts/
  validate.py           # CI schema-check
  eval.py               # eval: does the reviewer catch our own rules?
```

For **which bucket** a rule belongs in (the sorting test) and the rest of the maintenance
rationale, see [`CONTRIBUTING.md`](CONTRIBUTING.md).

## Rule schema (YAML)

```yaml
meta:
  pack: backend-go          # file identity
  description: ...
  language: en
rules:
  - id: go-no-passthrough   # stable, semantic, kebab-case, pack-prefixed
    topic: Architecture
    severity: blocker        # blocker | nit
    lintable: false          # true = mechanically checkable; offload target for our linter
    sources: [be-001]        # origin refs (source rule ids / logged review cases)
    ideals: [legibilidade]   # optional: ideals this rule feeds (see Notes)
    principle: One-line statement of the rule.   # optional if wrong/right is enough
    wrong:
      description: What the bad version does.
      code: |
        // verbatim code, no escaping needed
    right:
      description: What the good version does.
      code: |
        // ...
    reason: Why. The justification an agent cites when flagging.
    solution: Optional remediation guidance.
```

Notes:
- Code goes in block scalars (`|`) — verbatim, no `\n`/quote escaping.
- A rule may omit `wrong`/`right` and carry only `principle` + `reason` when no code
  pair adds value (common in `universal.yaml`).
- `id`s are stable: the eval asserts the review agent flags the matching `id`,
  and each `wrong`/`right` pair doubles as a test fixture (see `CONTRIBUTING.md`).
- `ideals:` (optional) tags a rule with the ideal(s) it feeds in an external
  ideal-based reviewer. It's a forward hook: a downstream tool can collect all
  rules carrying a given ideal's tag and hand them to that ideal's judge as
  deterministic evidence. Ignored by this repo's own reviewer/validator.

## Using this library

Agents should use these rules whenever required by a user, AGENTS.md or equivalent
and here's how to use this library:

Agents load rules **selectively** by the file types in a diff:
- `.go` change → `universal` + `packs/backend-go` + `packs/testing` + active org
- `.ts` / `.tsx` change → `universal` + `packs/backend-ts` + `packs/testing` + active org
- `.vue` change → `universal` + `packs/frontend-vue` + `packs/testing` + active org
- operational `.md` change (skills, agent prompts, cron payloads, adapter docs, runbooks) → `universal` + `packs/operational_markdown`

Some packs bind to a **workflow stage**, not a file type, so they load by review
context rather than by extension:
- planning a change → `packs/planning`
- writing commits / opening a PR → `packs/git` + `packs/pull_requests`
- infra/IaC changes → `packs/infra`

The "active org" is the company profile for the current repo (configured in that
repo's `AGENTS.md`). This keeps context small and avoids the "long guidance file
ignored" failure mode.

### Reviews

Whenever a task is completed using this standards the agent must start the reviewer sub
agent to check the newly made changes are matching the eng-standards.

If any parts of the code that were changed have dense business logic the reviewer agent
should be started again using a strong model (like Opus) and instructed to validate that
particular section of the code.
At the end report if he believes this code section is a good candidate to a high level
refactor focused review looking holistically for opportunities to shrink and simplify
that code. This review should also consider high level refactors including model changes
and changes in the overall project structure to address issues that might be making this
code more complex than necessary.

### Reporting issues & improvements

At the **end of a task** that used these standards, the consuming agent reports back so the
library can improve. Append a **comment** to the single open `improvements` issue in this
repo (find it with `gh issue list --label improvements --state open --limit 1`) covering:

- rough edges hit while applying a rule (unclear wording, false positive, missing case);
- a rule that should exist (a mistake the standards didn't catch) or one that misfired;
- any reviewer/tooling friction worth fixing.

Keep it **generic** — this repo is public, so never include client names, business logic,
internal paths, or confidential data. A scheduled maintenance agent distills these comments
into proposed rule PRs (see [`CONTRIBUTING.md`](CONTRIBUTING.md)); "nothing to report" is a
fine outcome.

#### What belongs in the improvements issue

- **What the issue is mainly for.** Post two kinds of report: (a) cases where the AI made a
  mistake against the standard the human expected, and (b) internal or logical conflicts
  between rules (two rules that cannot both be followed, or a rule that contradicts itself).
- **A codebase that breaks many rules is wrong; the rules are not.** If the repository you
  are working in violates a rule in many places, that is a finding about the repository, not
  evidence that the rule should change. The only exception is a problem that is genuinely
  impossible to fix in the codebase.
- **Loosening a rule goes to a human first.** Never post a request to loosen a rule or to add
  a carve-out unless a human was actually bothered by that rule. Before posting, ask the
  developer responsible for the task, and post only with their opinion attached. Without
  this check, models tend to ask for a rule to be loosened exactly when they are the ones
  breaking it.
- **State who is posting, and where the finding came from.** Every comment opens by naming
  its origin, so readers can tell a problem the AI found on its own from one a human raised:
  either `> Posted automatically by <agent> (AI agent) via a <run type> run — not written
  by <owner>.` (e.g. `> Posted automatically by Sylphie (AI agent) via a code-review run —
  not written by Vini.`, where `<owner>` is the human the agent works for) or "Posted by
  <agent name> (AI agent), reporting a problem raised by <human>". The human's name is
  enough; no human sign-off on the text is required.
- **Post only as the agent, never through a `gh` logged in as a human.** The `gh` on the
  machine running the agent usually belongs to a human. Post through the agent's own
  account (e.g. Sylphie uses `adapters/outbound/github/gh-syl.sh` in the sylphie repo); if
  unsure which account a `gh` is, run `gh api user --jq .login` and post only if the login
  is the agent's own bot account. If no such `gh` is available, do not post: put the text
  in your final report, opened with `> Written by <agent> (AI agent) during a <run type>
  run, posted by <owner> on its behalf.`, for the human to post. Never let an AI-written
  report read as if a human wrote it, and never attribute a finding to a human who did not
  raise it: a report filed from a human's account by an agent acting on its own reads as
  that human's opinion.

### Setup (distribution)

Consumers don't vendor this repo. They pull the latest into a shared cache:

```sh
make setup   # clones to ~/.cache/eng-standards, or pulls if already present
```

Always latest, no submodule, no filesystem-path assumptions. Public repo → no auth.

Before starting any new task you run `make setup` just to make sure you are using
the latest version of the library.

## Review & eval

`review/reviewer.md` is the adversarial reviewer prompt. It loads the packs that match
the changed file types, explores the repo (the top failure — "does this already
exist?" — is invisible from a diff), and emits findings keyed to rule `id`s plus three
mandatory pushback sections (design risks / decisions unsure / cheaper alternatives).
Wire it into a consuming repo via that repo's `AGENTS.md` or a Claude subagent; the
prompt is plain text, so swapping agents means rewriting only the wrapper.

The library's own `wrong` fixtures double as the eval (see [`CONTRIBUTING.md`](CONTRIBUTING.md)
for why, the bracket-only contract, and the negative-control caveat):

```sh
make eval                      # all fixtures (needs the `claude` CLI)
make eval ARGS="--limit 5"     # cheap smoke run
make eval ARGS="--ids go-no-stuttering,go-json-camelcase"
```

By default the eval shows the reviewer **only the bad code**; pass `--with-desc` to add
the diagnosis back (an easier run). Rules needing repo-wide context are tagged
`repo-context`, since the snippet-only eval understates them.

### The `lintable` flag

`lintable: true` marks a rule that can be checked mechanically (deterministic, no
judgment call). We plan to write our own linter and migrate these rules to it over
time. Anything a linter can enforce shouldn't spend agent tokens or risk AI drift — so
moving a rule out of the agent's context and into the linter both cuts cost and makes
enforcement deterministic. `lintable: false` rules require judgment and stay with the
agent.
