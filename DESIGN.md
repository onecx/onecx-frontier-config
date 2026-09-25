# OneCX Frontier — Multi-Role Ticket Refinement

Design doc, drafted 2026-09-24. Successor to the single-user `grill-me` skill: instead of one
person answering every question about a spec, a ticket is refined by whichever role(s) actually
need to weigh in — Business Analyst, Architect, UX Designer, Software Engineer, etc. — with an
agent deciding, per issue, who needs to answer next until the ticket is unambiguous.

Named **OneCX Frontier**, following the existing `onecx-*` naming convention (`onecx-local-env`,
`onecx-local-env-cli`, `tkit-dev-env`, …) and the design's own core vocabulary: a ticket has a
**frontier** — the set of roles whose open questions still block readiness — and the system's job
is to shrink it to empty.

Status: **design agreed, not yet built.** No repo has been created yet.

## 0. Naming

- **Central config repo:** `onecx-frontier-config` — holds only `roles/*.md` and `users.yml`
  (data, no code). Kebab-case, matches the existing `onecx-*` repo convention.
- **Skill/tool:** `OneCX Frontier`, invoked locally as `/frontier`. If/when the skill's own code
  is broken out of `~/.claude/skills` into its own repo, name it `onecx-frontier` to mirror the
  config repo (`onecx-frontier` = code, `onecx-frontier-config` = data — same split pattern as
  e.g. a Helm chart repo vs. its values repo).
- Labels (`frontier:<role-code>`, `frontier:ready`) and question IDs (`Q-<ROLE-CODE>-1.1`) already
  use this vocabulary natively — no renaming needed there.

## 1. Problem

`grill-me` assumes one person can answer every open question about a plan. In practice, different
questions about the same ticket belong to different roles (a UX question isn't the Architect's to
answer, an infra question isn't the BA's). We need a system where:

- an issue tracks *which role(s)* still owe an answer,
- an agent decides who's asked next by reading the issue and matching open questions against role
  descriptions,
- re-engaging a role that already answered something is minimized — batch, don't ping repeatedly,
- roles and the humans behind them are configured centrally, independent of any one project repo,
- the issue tracker is GitHub Issues today, but the design shouldn't hard-wire that (Jira later).

## 2. Non-goals (for now)

- No server-side automation (no GitHub Action, no bot account, no webhook listener). Everyone runs
  the skill locally, from their own machine, under their own GitHub identity.
- No Jira support yet — only the data model is kept issue-system-agnostic.
- No enforcement of role catalog per-repo (v1 has one global role catalog in one central repo).

## 3. Architecture

Two pieces:

1. **`onecx-frontier-config`** (new, not yet created) — the single source of truth for role
   definitions and the user↔role mapping. Read-only from the skill's perspective at runtime.
2. **`/frontier` skill** — invoked locally by any participant. Reads the central config (via a
   local cache), reads the target GitHub issue's full comment history, decides readiness and next
   steps, and writes back to the issue via the invoking user's own `gh` credentials. Fully
   stateless between runs: all state needed to act lives in (a) the central config repo and (b)
   the GitHub issue itself (labels + comments). No separate ledger/database.

```
 ┌───────────────────────┐      git pull (cached)      ┌──────────────────┐
 │ onecx-frontier-config  │ ───────────────────────────▶│ local cache      │
 │  roles/*.md             │                             │ ~/.cache/frontier │
 │  users.yml              │                             └──────────────────┘
 └───────────────────────┘                                        │
                                                                     ▼
                                                        ┌─────────────────────┐
   whoever's turn it is   ──── runs `/frontier` ───────▶│   frontier skill     │
   (their own `gh` auth)                                │  (runs locally)      │
                                                        └─────────────────────┘
                                                                     │
                                                     reads/writes via `gh`
                                                                     ▼
                                                        ┌─────────────────────┐
                                                        │   GitHub issue       │
                                                        │  labels + comments   │
                                                        └─────────────────────┘
```

## 4. Central config repo (`onecx-frontier-config`)

### 4.1 `roles/*.md` — one file per role

Each role is a Markdown file with frontmatter:

```markdown
---
name: Architect
code: ARCH        # stable short code, used in question IDs (Q-ARCH-1.1) — never reuse/rename
---

## Answers

What this role is responsible for deciding/confirming (be specific — this is what the agent
matches open questions against to decide who's asked next).

## Does not answer

Explicitly out of scope for this role, so the agent doesn't misroute questions here.
```

`code` is explicit and permanent, not auto-derived — it gets baked into issue-comment history and
must never collide or change meaning once used.

v1 role set (adjust content, not structure): Business Analyst (`BA`), Architect (`ARCH`),
UX Designer (`UX`), Software Engineer (`SE`). Global catalog — not customized per repo/project for
v1 (revisit if a project genuinely needs a role none of these cover).

### 4.2 `users.yml` — user↔role mapping, issue-system-agnostic

```yaml
users:
  - name: Jane Doe
    roles: [architect]
    identities:
      github: janedoe-gh
      # jira: janedoe          # future, same shape, additive only
  - name: John Smith
    roles: [business-analyst, architect]   # a person can hold multiple roles
    identities:
      github: jsmith
```

A role can map to multiple people; a person can map to multiple roles. Adding Jira later is just
another key under `identities` — no schema change.

## 5. Local setup

Which config repo applies is resolved **per target repo**, not only from a machine-wide default —
a project can pin its own config repo (e.g. a different `onecx-frontier-config` fork per client),
so contributors don't all have to bootstrap the same one by hand:

1. The target repo's own `.frontier.yml` at its root, if committed there:
   ```yaml
   config_repo: https://github.com/onecx/onecx-frontier-config
   ```
   Fetched directly via the GitHub API (`gh api repos/<owner>/<repo>/contents/.frontier.yml`),
   regardless of whether that repo happens to be checked out locally.
2. Otherwise, `config_repo` in `~/.config/frontier/config.yml` (the machine-wide default).
3. Neither exists → first-run bootstrap: prompt once for a config repo URL and write it to
   `~/.config/frontier/config.yml`.

Whichever config repo is resolved, its local cache lives at `~/.cache/frontier/<owner>-<repo>` of
that config repo (so several can be cached side by side), shallow-cloned if absent, else
`git pull --ff-only`. Resolution and refresh are **session-scoped**: done once per conversation
per target repo, like identity (§6.1) — roles and mappings are assumed stable within a session.
`~/.config/frontier/config.yml` also holds the optional `default_repo`
(see 6.2), which stays machine-wide only — it's a fallback for *which* repo to target when not
inside any checkout, not a config-repo selector.

## 6. Invocation

```
/frontier [issue-url] [initial requirement content]
```

### 6.1 Identity resolution

- Resolved **once per session**, not once per invocation — assume roles don't change mid-session,
  so a second `/frontier` run later in the same conversation reuses the login/role already
  resolved instead of re-checking.
- First resolution: current GitHub login via `gh api user`, looked up in `users.yml` →
  `identities.github`.
- No match, or matches more than one role: ask the user directly which role they're acting as
  right now rather than guessing.

### 6.2 Target repo (new-issue mode only)

When invoked with requirement content but no issue URL (creating a fresh issue):

1. If run inside a project repo checkout, infer the target repo from `git remote`.
2. Otherwise, ask for the target repo (`--repo owner/name` or interactively), and offer to save it
   as `default_repo` in the local config for next time (relevant for roles like BA who may not
   have project source repos checked out locally).

### 6.3 Continuing an existing issue

Given an issue URL: take one **snapshot** per run — the issue (title, body, labels, `updated_at`)
and its comments (REST numeric `id`, author, timestamps, `html_url`, body) via the REST API,
written as compact JSON to a per-run directory and queried with `jq` rather than printed whole.
This snapshot is the *entire* state of the refinement for that run; analysis works from it without
further reads until the write phase (§10). A new run always takes a fresh snapshot — others may have
written since the last one.

### 6.4 Performance principle

Spend reads only where state can change. Session-scoped (once per conversation): identity, config
repo resolution + cache refresh, label preflight. Run-scoped (once per `/frontier` run): the issue
snapshot. Write phase: one narrow fingerprint read before writing, write responses reused as
confirmation, one label read to verify.

## 7. Readiness analysis (what the agent does on every invocation)

1. Take the snapshot (§6.3).
2. Determine which roles are actually **relevant** to this issue. A role that already has a
   tracking comment is engaged, hence relevant — no need to re-judge it. For the rest, match the
   issue content against each role's "Answers" / "Does not answer" sections — dynamically, per
   issue. Not every issue needs every role (a backend migration ticket may never need the UX
   Designer). Irrelevant roles are never engaged and never block readiness.
3. For each relevant role, using the full thread history, determine: open questions, answered
   questions, and anything provisionally invalidated by a later answer that this role still needs
   to confirm. This is re-derived from scratch every run — no separate queue file.
4. Decide, per relevant role, whether they currently have an open ask.
   - If that role is the **invoking user's own role** (resolved in §6.1): don't just report the
     open question — ask it in the conversation right now, hold the answer to the §8.2 bar on the
     spot (partial or vague → follow up in conversation immediately, saving an async round-trip),
     record it into that role's tracking comment, then re-evaluate step 3 from the snapshot plus
     the new answer (no re-fetch), since it may reshape what other roles are owed.
   - For every other role: apply/remove `frontier:<role-code>` labels accordingly (see §9) and ask
     asynchronously via a GitHub comment (§8.1) — they aren't in this conversation to answer now.
   Multiple roles can be concurrently "on the clock" — frontiers are independent unless a question
   genuinely depends on another still being open.
5. The spec must name the **implementation repository** (or repositories) — often not the repo the
   issue lives in (e.g. issues in `onecx/internal-tasks`). Inferred first: stated in the body,
   settled in the thread, or implicit from context → no question. Only when it isn't known is it
   asked. When creating a new issue, the creator is asked on the spot. If they don't know, the issue is
   created anyway and it stays open for later. On an existing issue, or when the creator couldn't
   answer, it's
   an open entry for Architect *or* Software Engineer (both roles' "Answers" list it), whichever
   costs no extra contact: the invoking user if they hold either role, else whichever already has
   an open turn, else the Architect. The frontier can't clear without it.
6. If every relevant role's frontier is clear (including the invoking user's, after step 4), and
   `frontier:ready` wasn't already set: invoke the `to-spec` skill in **draft-only** mode, with the
   issue body plus every relevant role's full tracking-comment chain as its context (in place of a
   live conversation) and the implementation repository to explore. It writes the spec to a file
   and publishes nothing. The spec opens with an `**Implementation repository:**` line. Frontier
   then publishes it as the **issue body**, not a comment. If the original body has substance the
   spec doesn't make redundant, it's first posted verbatim as a
   `📜 **Original issue description**` comment for later reference. Then `frontier:ready` is
   applied. This fires once, on the run where the frontier first clears; later runs against an
   already-ready issue don't regenerate it. Drafting happens before the write-phase check (§10),
   so the slow step doesn't widen the race window. Because frontier publishes instead of
   `to-spec`, frontier applies `to-spec`'s `ready-for-agent` label itself, alongside
   `frontier:ready`. Other systems pick up agent-ready work by `ready-for-agent`.

## 8. Question / answer protocol (lives entirely in ordinary issue comments)

### 8.0 One comment per role — and the authorship wall

Each role gets a single running comment holding its whole Q&A history on the issue: every question
asked of that role and, inline beneath each, its answer once resolved. Entry format:

```
🎯 **Frontier — Architect**

**Q-ARCH-1.1**
<question body>
✅ Answered by @janedoe: <answer, or a one-line paraphrase if it arrived via §7 step 4's
synchronous path>
```

An entry with no `✅ Answered by` line is still open. IDs are hierarchical per role:
`Q-<CODE>-<major>.<minor>` — a new major number per distinct question topic, a `.minor` for a
follow-up on an existing one (mirrors this doc's own numbering scheme).

**The authorship wall:** the GitHub API only lets a comment's original author (or a repo admin)
edit it. Since there's no bot account — every write happens under whichever human is currently
running `/frontier` — a later run is regularly *unable* to edit a tracking comment an earlier run
(by a different person) created. Considered and rejected: giving everyone Admin (too broad a
grant beyond what §9 already assumes), and a shared bot credential just for tool writes (would
have solved it cleanly, but adds a credential to manage that the team preferred to avoid for now).
Resolution: accept a short chain instead of a strict single comment —
1. Find the role's most recent tracking comment.
2. Current user is its author → edit it directly.
3. Otherwise → post a new comment for the role (same header, noting `continued from <link>`) and
   treat it as the active one going forward; older ones stay as read-only history.

Reading a role's history (§7 step 3) means reading its whole chain, oldest first, not just the
latest comment — an older one can still hold an entry no later one answered.

### 8.1 Asking

New question, or a follow-up on one already open: append an entry (or a `.minor` entry) to the
role's active tracking comment, per 8.0.

### 8.2 Resolving

Answer found in the thread, or arriving synchronously (§7 step 4): edit the entry it answers, in
the role's active tracking comment, to add its `✅ Answered by` line. The answer's content comes
from the human's own words (found in the thread, or given directly in conversation); only the
tracking comment is ever edited to record it — a human's own comment is never touched.

`✅` requires the answer to meet the entry's **whole** ask and be **actionable** — concrete enough
to implement or verify (exact wording, behavior, testable constraints).

- **Partial** (compound question, some parts answered): record `◐ Partial — @login: <what was
  answered>` under the entry and add a `.minor` entry for exactly the missing part. The parent gets
  its `✅` line, stating the complete answer, once its last `.minor` is answered.
- **Vague** (e.g. "have announcement wording"): not an answer. The entry stays open and gets a
  focused `.minor` follow-up asking for concrete wording, behavior, and testable constraints.

### 8.3 Minimal-contact re-ask strategy

If a later answer invalidates something an earlier role already settled, that role is **not**
re-pinged immediately. The concern is queued conceptually (not persisted anywhere — re-derived
fresh from thread history each run) and only surfaced the next time that role would naturally be
addressed anyway, batched into one consolidated ask rather than a stream of separate pings.

## 9. Labels

- `frontier:<role-code>` (e.g. `frontier:arch`) — this role currently owes an answer. Multiple can
  be set at once.
- `frontier:ready` — every relevant role's frontier is clear. Reserved, stable name/meaning: this
  is the intended hook for a future automated pipeline stage (auto ticket-splitting /
  implementation), so its semantics should not change casually later.
- `ready-for-agent` — the shared triage state (from the `triage`/`to-spec` skill family) that other
  systems use to pick up agent-ready work. Applied together with `frontier:ready` on clearing,
  before it; `frontier:ready` goes last as the marker that the whole transition finished.

**Preflight** (session-scoped, per target repo): list the labels frontier writes once and create
any missing one before the first transition, with canonical styling — `frontier:<code>`: color
`FBCA04`, description "Frontier: <Role Name> owes an answer"; `frontier:ready`: color `0E8A16`,
description "Frontier: all relevant roles clear"; `ready-for-agent`: color `0E8A16`, description
"Fully specified, ready for an AFK agent" (created only if the repo doesn't already have it). This matters because a combined
`gh issue edit --remove-label X --add-label Y` can apply the removal and then fail on a missing
label, leaving the issue half-transitioned.

Labels are written by the invoking user's own `gh` auth — no bot account. Assumption: everyone
participating in a role has at least Triage-level access on the relevant repos (needed to add/
remove labels). Flagged as an assumption to confirm is realistic org-wide, not verified here.

## 10. Concurrency safety

No server-side lock exists, so writes are optimistic, batched into one phase per run —
**plan, check, apply, verify**:

1. **Plan** every write of the run up front (tracking-comment edits/new comments, label adds and
   removes, whether the frontier clears).
2. **Check once**, immediately before the first write: a compact fingerprint — the issue's
   `updated_at`, sorted label names, and each comment's `id` and `updated_at` — compared against
   the snapshot. Any difference →
   write nothing, tell the user to re-run. One check for the batch rather than one per write keeps
   reads down; the remaining race window is the few seconds of the write phase itself.
3. **Apply**: comments first (the API response echoes the saved comment and serves as
   confirmation); if the frontier clears, the original-description comment and then the body
   replacement with the drafted spec, in that order so the original is never lost; then labels — one label
   per `gh issue edit` call, adds before removes, `ready-for-agent` then `frontier:ready` last on
   clearing. Only `frontier:*` labels and `ready-for-agent` are ever touched; only the current user's own comments are ever edited (§8.0).
4. **Failed writes may be partial**: re-fetch just the affected resource before retrying or
   reporting — never assume a failed command changed nothing.
5. **Verify** with one label read: each role still holding an open entry has its `frontier:<code>`,
   no other role does; on clearing, no `frontier:<code>` remains and both `ready-for-agent` and
   `frontier:ready` are present.

## 11. Explicitly deferred / not decided

- Hosting location (org/group) of `onecx-frontier-config` — name is set, host isn't.
- Exact wording of the v1 role descriptions (draft placeholders, refine with real role-holders).
- Jira adapter implementation (schema is ready for it; no code yet).
- Any GitHub Action / automation triggered by `frontier:ready` (label is reserved for this, nothing
  built).
- Fallback for participants without Triage access (assumed unnecessary; revisit if untrue).

## 12. Next steps

1. ~~Create the `onecx-frontier-config` repo; add `roles/*.md` (draft content for the four v1
   roles) and an initial `users.yml`.~~ Done — [onecx/onecx-frontier-config](https://github.com/onecx/onecx-frontier-config).
2. ~~Build the `/frontier` skill implementing §5–§10.~~ Done —
   `~/.claude/skills/frontier/SKILL.md` (+ `SETUP.md` for first-run bootstrap).
3. Fill in real GitHub-username-to-role mappings in `users.yml` (in progress).
4. Dry-run by hand against one real issue before considering any further automation.
