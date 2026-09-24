---
name: frontier
description: Advance multi-role refinement of a GitHub issue — decide which role (Business Analyst, Architect, UX Designer, Software Engineer, ...) owes the next answer, post or resolve their questions, and track readiness via labels. Invoked as /frontier.
disable-model-invocation: true
---

# OneCX Frontier

Where `grill-me` assumes one person can answer every open question about a ticket, frontier
assumes the questions belong to different roles. Each run: read the issue fresh, work out which
roles still owe an answer (the **frontier**), and either ask, resolve, or declare it clear.

There is no separate state store. Everything you need to decide what happens next lives in two
places, read fresh on **every** invocation: the config repo (roles + user mapping) and the target
GitHub issue itself (body, comments, labels). Never rely on issue state read earlier in this
conversation, even from a `/frontier` run moments ago — someone may have written to the issue
since. Re-fetch.

## Reference docs

- [SETUP.md](SETUP.md): one-time local bootstrap, only needed the first time frontier runs on a
  machine.

## Step 1 — What are we working on

Parse the invocation to find the **target repo** first — which config repo applies (Step 2)
depends on it:

- An issue URL/`owner/repo#number` → target repo is embedded in it; continuing that issue.
- No issue reference, but requirement content → creating a new issue. Resolve the target repo:
  current directory's `git remote` if it's a checkout of a project repo, else the user config's
  `default_repo` (Step 2), else ask (and offer to save the answer as `default_repo` for next time).
  Don't create the issue yet — Step 4 does that, once identity is resolved.
- Neither → ask what ticket to work on.

## Step 2 — Config repo

A project can pin its own config repo by committing `.frontier.yml` at its root:

```yaml
config_repo: https://github.com/onecx/onecx-frontier-config
```

Check the target repo for it first — regardless of whether it's checked out locally:

```
gh api repos/<owner>/<repo>/contents/.frontier.yml --jq '.content' | base64 -d
```

Found → that's the config repo for this run. Not found (404) → fall back to `config_repo` in
`~/.config/frontier/config.yml`. Neither exists → this machine has never run frontier and this
project hasn't pinned one: follow [SETUP.md](SETUP.md), then continue here.

Once resolved, refresh the local cache before doing anything else (keyed by config repo URL, since
different projects may point at different ones):

```
git -C ~/.cache/frontier/<config-repo-slug> pull --ff-only
```

This gives you `roles/*.md` (each with `name` and `code` frontmatter, an "Answers" section, a
"Does not answer" section) and `users.yml` (`users[].roles`, `users[].identities.github`).

## Step 3 — Who's asking

Once per session, not once per invocation: if you already resolved this earlier in the current
conversation, reuse that login and role — roles don't change mid-session, so skip straight to
Step 4.

Otherwise, resolve it now and hold onto it for the rest of the session:

```
gh api user --jq .login
```

Match against `users.yml` → `identities.github`. No match, or matches more than one role: ask the
user directly which role they're acting as right now — don't guess.

## Step 4 — Get the issue

Creating a new issue (Step 1 found content, no existing issue): create it now
(`gh issue create --repo <repo> --title ... --body ...`) with the current user's role attributed
in the body. Treat this role's own concerns as already addressed for this draft — they just wrote
it, there's nothing to ask them about their own submission — then continue to Step 5.

Continuing an existing issue: fetch it.

```
gh issue view <number> --repo <owner/repo> --json number,title,body,author,labels,comments,url
```

This is the entire history you have to work with. No prior triage notes, no hidden queue — if it
isn't in the body, a comment, or the current labels, it doesn't exist yet.

## Step 5 — Work out the frontier

For each role in the config repo, decide if it's **relevant** to this specific issue by matching
the issue content against that role's "Answers" section (and ruling it out via "Does not answer").
Not every issue needs every role — a pure infra ticket may never need the UX Designer. Irrelevant
roles are never engaged and never block readiness.

For each *relevant* role, read the full comment thread and work out, fresh, every time:

- questions already asked of them that remain unanswered,
- questions a later answer has provisionally invalidated that they still need to confirm,
- whether they currently have an open turn (a `frontier:<code>` label already set).

Multiple roles can be open at once — independent frontiers don't need to serialize. A role's
frontier only stays open because of a real unanswered or reopened question, never because of a
turn-taking rule.

If a relevant role has no open turn yet but has an open question to answer (either a fresh one or
a reopened one from Step 7), give them one — but *how* depends on whether they're the one you're
talking to right now:

- **The role resolved in Step 3 (whoever invoked you):** they're present in this conversation.
  Don't just report the open question and stop — go to [Step 6](#step-6--if-its-your-turn-answer-now).
- **Any other role:** apply `frontier:<code>` and post/append per [Asking](#asking); they aren't
  here to answer synchronously.

If every relevant role's frontier is clear (including the invoking user's, after Step 6), apply
`frontier:ready` (see [Labels](#labels)) instead of any role label.

## Step 6 — If it's your turn, answer now

If the role resolved in Step 3 has an open question — one it already had, or one this very run's
Step 5 just opened or reopened for it — ask it here instead of leaving it to a status report:

1. Show the exact open question(s) for that role: their `Q-<CODE>` ids and full text.
2. Wait for the user's answer.
3. Record it in that role's tracking comment per [Resolving](#resolving), attributed to the
   current user by name — same mechanism as any other answer, just arriving synchronously instead
   of found in the thread.
4. Re-run Step 5 — the new answer may open, close, or reshape questions for other roles.

Skip this step entirely if the invoking user's role has no open question this run.

## Step 7 — Minimal-contact re-asks

When a later role's answer invalidates something an earlier role already settled, don't re-ping
them immediately. Note it, and only surface it the next time that role would naturally be
addressed anyway — folded into that same ask, not a separate one. There is nothing to persist for
this: re-derive it from the thread every run, the same way you derive everything else.

## One comment per role — and the authorship wall

Each role gets a single running comment holding its whole Q&A history on this issue: every
question asked of that role and, inline beneath each, its answer once resolved. Address the role,
not a person — a role can have several people behind it. Entry format:

```
🎯 **Frontier — <Role Name>**

**Q-<CODE>-<major>.<minor>**
<question body>
✅ Answered by @<github-login>: <answer, or a one-line paraphrase if it arrived via Step 6>
```

An entry with no `✅ Answered by` line is still open. IDs are hierarchical per role: bump
`<major>` for a new question topic, add a `.minor` for a follow-up on an existing one.

GitHub only lets a comment's original author (or a repo admin) edit it — you're running as
whichever human invoked you, and that changes from run to run, so you will regularly be unable to
edit the comment a *previous* run created. Handle this in [Asking](#asking) and
[Resolving](#resolving) the same way:

1. Find the role's most recent tracking comment (search comments for the `🎯 **Frontier — <Role
   Name>**` header; there may be more than one — see step 3).
2. Its author is the current user (Step 3's login)? Edit it directly.
3. Otherwise, post a **new** comment for this role — same header, first line noting
   `_(continued from <link to the previous one>)_` — and use that going forward. This is now the
   role's active tracking comment; older ones stay as read-only history.

A role's frontier can therefore span a short chain of comments. When reading its history (Step 5),
read the whole chain, oldest first, not just the latest — an older one can still hold an entry no
later one answered.

## Asking

New question, or a follow-up on an already-open one: append an entry (or a `.minor` entry) to the
role's active tracking comment, per the rule above.

## Resolving

Answer found in the thread, or arriving synchronously via Step 6: edit the entry it answers, in
the role's active tracking comment, to add its `✅ Answered by` line — never edit a human's own
comment; the answer's *content* comes from there, but it's recorded into the tracking comment, not
onto their comment.

## Labels

- `frontier:<code>` (e.g. `frontier:arch`, lowercase) — this role currently owes an answer.
  Several can be set at once.
- `frontier:ready` — every relevant role's frontier is clear. Stable, reserved name: a future
  automation stage keys off it, so don't repurpose it.

## Writing safely

No server enforces exclusivity between concurrent runs — you do:

- Immediately before any write (comment post, comment edit, or label change), re-fetch exactly the
  thing you're about to touch (that comment's body, or the issue's current labels) and compare it
  to what you read in Step 4/5. Changed since then → stop and tell the user to re-run rather than
  write over it.
- Add or remove only the specific `frontier:<code>` label(s) the current transition calls for.
  Never replace the whole label set.
- Only ever create new comments or edit your own — as above.
