---
name: frontier
description: Advance multi-role refinement of a GitHub issue — decide which role (Business Analyst, Architect, UX Designer, Software Engineer, ...) owes the next answer, post or resolve their questions, and track readiness via labels. Invoked as /frontier.
disable-model-invocation: true
---

# OneCX Frontier

Where `grill-me` assumes one person can answer every open question about a ticket, frontier
assumes the questions belong to different roles. Each run: snapshot the issue, work out which
roles still owe an answer (the **frontier**), then ask, resolve, or declare it clear.

There is no separate state store: the config repo (roles + user mapping) and the GitHub issue
itself (body, comments, labels) hold everything.

## Reference docs

- [SETUP.md](SETUP.md): one-time local bootstrap, only when no config repo can be resolved.

## Session-scoped vs. run-scoped

Spend reads where state can actually change:

- **Session-scoped** — resolve once per conversation, reuse on every later `/frontier` run:
  identity (Step 3), config repo resolution and cache refresh per target repo (Step 2), label
  preflight per target repo (Step 4).
- **Run-scoped** — one **snapshot** of the issue per run (Step 4). Analysis works from the
  snapshot; the only further reads in a run are the narrow fingerprint and label check in Step 8.
  Issue state from an *earlier* run is stale — others may have written since — so each run takes
  its own snapshot.

## CLI conventions

- Prefix reads with `GH_PAGER=cat PAGER=cat NO_COLOR=1` so output stays machine-readable.
- Write JSON to the run directory and query it with `jq`; print only the fields you need, never a
  whole response into context. Run directory: `/tmp/frontier-<owner>-<repo>-<number>/` (`mkdir -p`
  it first). Shell state doesn't carry between commands, so spell the path out in each one — `$run`
  below stands for it.
- Use the REST API for comments: comment edits need the numeric REST `id`.

## Step 1 — What are we working on

Find the **target repo** first — which config repo applies (Step 2) depends on it:

- An issue URL/`owner/repo#number` → target repo is embedded in it; continuing that issue.
- No issue reference, but requirement content → creating a new issue. Target repo: current
  directory's `git remote` if it's a project checkout, else the user config's `default_repo`, else
  ask (and offer to save the answer as `default_repo`). Step 4 creates the issue, once identity is
  known.
- Neither → ask what ticket to work on.

## Step 2 — Config repo (session-scoped)

Already resolved for this target repo this session → reuse it, skip to Step 3.

A project can pin its own config repo with `.frontier.yml` at its root
(`config_repo: https://github.com/onecx/onecx-frontier-config`). Check the target repo first,
whether or not it's checked out locally:

```
GH_PAGER=cat gh api repos/<owner>/<repo>/contents/.frontier.yml --jq '.content' | base64 -d
```

Found → that's the config repo. 404 → `config_repo` from `~/.config/frontier/config.yml`. Neither
→ follow [SETUP.md](SETUP.md), then continue here.

The cache lives at `~/.cache/frontier/<owner>-<repo>` of the *config* repo (e.g.
`~/.cache/frontier/onecx-onecx-frontier-config`). Clone it with `git clone --depth 1` if absent,
else `git -C <cache> pull --ff-only`.

It holds `roles/*.md` (frontmatter `name` and `code`, sections "Answers" and "Does not answer")
and `users.yml` (`users[].roles`, `users[].identities.github`).

## Step 3 — Who's asking (session-scoped)

Already resolved this session → reuse it, skip to Step 4. Otherwise:

```
GH_PAGER=cat gh api user --jq .login
```

Match against `users.yml` → `identities.github`. No match, or more than one role: ask the user
which role they're acting as right now.

## Step 4 — Snapshot the issue (run-scoped)

**Label preflight** (session-scoped, per target repo): list the labels frontier writes once, and
create any that are missing — one per role in the catalog, `frontier:ready`, and `ready-for-agent`:

```
GH_PAGER=cat gh label list --repo <owner>/<repo> --limit 500 --json name \
  --jq '.[].name | select(startswith("frontier:") or . == "ready-for-agent")'
gh label create 'frontier:<code>' --repo <owner>/<repo> --color FBCA04 --description 'Frontier: <Role Name> owes an answer'
gh label create 'frontier:ready'  --repo <owner>/<repo> --color 0E8A16 --description 'Frontier: all relevant roles clear'
gh label create 'ready-for-agent' --repo <owner>/<repo> --color 0E8A16 --description 'Fully specified, ready for an AFK agent'
```

**New issue:** `gh issue create --repo <repo> --title ... --body ...`, with the current user's role
attributed in the body. Treat that role's concerns as addressed for this draft — they just wrote
it. Before creating it, if the implementation repository (Step 5) isn't implicit from the content
or the target repo, ask the creator now, while they're here, and put it in the body. They don't
know → create the issue anyway; it stays an open entry for Step 5 to route. You know the
whole snapshot already (your body, no comments, no labels) — no fetch needed.

**Existing issue:** one snapshot, two calls:

```
GH_PAGER=cat NO_COLOR=1 gh api repos/<o>/<r>/issues/<n> \
  --jq '{title, body, updated_at, labels: [.labels[].name]}' > "$run/issue.json"
GH_PAGER=cat NO_COLOR=1 gh api --paginate repos/<o>/<r>/issues/<n>/comments \
  --jq '.[] | {id, user: .user.login, created_at, updated_at, html_url, body}' > "$run/comments.jsonl"
```

This snapshot is the entire history for this run: if it isn't in the body, a comment, or the
labels, it doesn't exist yet.

## Step 5 — Work out the frontier

**Relevance.** A role with a tracking comment is already engaged, hence relevant. For every other
role, match the issue content against its "Answers" section (ruled out by "Does not answer").
Irrelevant roles are never engaged and never block readiness.

For each relevant role, from its tracking-comment chain and the human comments in the snapshot:

- entries still open (see [Resolving](#resolving) for what counts as answered),
- answers in human comments that resolve an open entry,
- settled entries a later answer has invalidated (see Step 7).

Roles are independent: several can be open at once. A role stays open only while it holds a real
open entry.

A relevant role with an open entry needs to be asked — how depends on who's here:

- **The invoking user's role (Step 3):** they're present. Go to
  [Step 6](#step-6--if-its-your-turn-answer-now).
- **Any other role:** plan an entry per [Asking](#asking) and a `frontier:<code>` label.

**Implementation repository.** The spec must name the repository (or repositories) the work lands
in — often not the repo the issue lives in (e.g. an issue in `onecx/internal-tasks`). Infer it
first: stated in the body, settled in the thread, or implicit from context (the issue lives in the
code repo it concerns, or the content unambiguously names one) → use it, no question. Only when it
isn't known does it become an open entry, and the frontier can't clear without it. Architect and
Software Engineer can both answer it — put it to whichever costs no extra contact: the invoking
user if they hold either role, else whichever of the two already has an open turn, else the
Architect.

Every relevant role clear (after Step 6) and `frontier:ready` not in the snapshot → this run
clears the frontier; Step 8 handles the transition. Already `frontier:ready` → nothing to write.

## Step 6 — If it's your turn, answer now

The invoking user's role has an open entry (existing, or opened this run):

1. Show the open entries for that role: `Q-<CODE>` ids and full text.
2. Wait for the answer, then hold it to the [Resolving](#resolving) bar right here: partial or
   vague → ask the focused follow-up in the conversation now. One extra turn here saves a whole
   async round-trip.
3. Plan the tracking-comment update per [Resolving](#resolving), attributed to the current user.
4. Re-evaluate Step 5 from what you already hold — the snapshot plus this answer. No re-fetch.

## Step 7 — Minimal-contact re-asks

When a later answer invalidates something an earlier role settled, hold it until that role is next
addressed anyway, and fold it into that same ask. Nothing to persist: it's re-derived from the
thread each run.

## Step 8 — Write: plan, check, apply, verify

1. **Plan** every write of the run up front: each role's tracking-comment edit or new comment
   (bodies written to `$run/<code>.md`), labels to add, labels to remove, and whether this run
   clears the frontier. Clearing → also draft the spec now, before the check:
   - Call the Skill tool for `to-spec`, giving it the issue body plus every role's full
     tracking-comment chain (oldest first) as its context in place of a live conversation, and the
     implementation repository to explore.
   - Tell it explicitly: **draft only** — write the spec to `$run/spec.md` and publish nothing, no
     issue, comment, or label. Frontier publishes it as the issue body (step 4).
   - The spec opens with `**Implementation repository:** <owner/repo>` (one line per repo) above
     the `to-spec` template sections.
2. **Check once**, right before the first write — compare with the snapshot:
   ```
   GH_PAGER=cat gh api repos/<o>/<r>/issues/<n> --jq '{updated_at, labels: ([.labels[].name] | sort)}'
   GH_PAGER=cat gh api --paginate repos/<o>/<r>/issues/<n>/comments --jq '.[] | "\(.id) \(.updated_at)"'
   ```
   Any difference → stop, write nothing, tell the user to re-run.
3. **Comments:** edit with `gh api -X PATCH repos/<o>/<r>/issues/comments/<id> -F body=@$run/<code>.md`;
   create with `gh api repos/<o>/<r>/issues/<n>/comments -F body=@$run/<code>.md`. The response
   echoes the saved comment — that's your confirmation, no re-read.
4. **Clearing the frontier** — the spec becomes the issue body:
   - Original body has substance the spec doesn't make redundant (anything beyond an empty or
     placeholder body) → first post it as a comment, so it's preserved before anything is replaced:
     ```
     📜 **Original issue description** — replaced by the Frontier spec

     <original body, verbatim>
     ```
   - Then replace the body:
     `gh api -X PATCH repos/<o>/<r>/issues/<n> -F body=@$run/spec.md`.
5. **Labels:** one `gh issue edit --add-label` or `--remove-label` per label, never combined —
   adds first, then removes. Clearing adds `ready-for-agent` (other systems pick up agent-ready
   work by it), then `frontier:ready` last. Those two and `frontier:<code>` are the only labels
   frontier touches.
6. **A failed write may be partial.** Re-fetch just that resource (the comment, the issue body, or the label list)
   before retrying or reporting.
7. **Verify** with one label read: a `frontier:<code>` for each role still holding an open entry
   and none for any other role; on clearing, no `frontier:<code>` left and both `ready-for-agent`
   and `frontier:ready` present. Report any mismatch to the user specifically.

## One comment per role — and the authorship wall

Each role gets a single running comment holding its whole Q&A history on this issue: every entry
asked of that role and, beneath each, its answer. Address the role, not a person — a role can have
several people behind it.

```
🎯 **Frontier — <Role Name>**

**Q-<CODE>-<major>.<minor>**
<question body>
✅ Answered by @<github-login>: <answer>
```

IDs are hierarchical per role: bump `<major>` for a new topic, `.minor` for a follow-up.

GitHub only lets a comment's author (or a repo admin) edit it, and you run as whichever human
invoked you. Decide from the snapshot's `user` field, before writing:

1. Take the role's most recent tracking comment (header `🎯 **Frontier — <Role Name>**`).
2. Its author is the current user → edit it.
3. Otherwise → new comment with the same header and a first line
   `_(continued from <html_url of the previous one>)_`. This becomes the active one; older ones are
   read-only history.

A role's history is its whole chain, oldest first — an older comment can still hold an open entry.

## Asking

Append an entry (or a `.minor` follow-up) to the role's active tracking comment.

## Resolving

`✅ Answered by` goes on an entry only when the answer meets its whole ask **and** is
**actionable**: concrete enough to implement or verify — exact wording, behavior, and constraints a
test could check.

- **Partial** (a compound entry, some parts answered): add
  `◐ Partial — @<login>: <what was answered>` beneath it and a `.minor` entry for exactly the
  missing part. The parent gets its `✅` line, stating the complete answer, once its last `.minor`
  is answered.
- **Vague** (e.g. "have announcement wording"): the entry stays open; add a focused `.minor`
  asking for the concrete wording, behavior, and testable constraints.

The answer's content comes from the human's words — found in a thread comment, or given in
conversation — and is recorded into the tracking comment. A human's own comment is never edited.

## Labels

- `frontier:<code>` (lowercase, e.g. `frontier:arch`) — this role holds an open entry. Several can
  be set at once.
- `frontier:ready` — every relevant role is clear. Stable, reserved name: a future automation
  stage keys off it.
- `ready-for-agent` — the shared triage state other systems use to pick up agent-ready work;
  applied together with `frontier:ready` when the frontier clears.
