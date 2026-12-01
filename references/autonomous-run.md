# Autonomous Runs — Phase Loop, Stop Set, Handoff and Report Templates

Load when the user says "autopilot" or some form of "gather context, plan, iterate through
all phases, review after each, stop only when blocked". This is the most common request
shape the doctrine met in the field; the protocol below is what the sessions the user
praised did.

## 0. Autopilot mode

Field failure it fixes: every phase ended in a PR, the next phase built on it, and
committing or pushing was not granted, so the conductor's only legal move was to wait for
"merged" / "continue" between phases.

- **On:** the user says "autopilot" (or `/fable-legacy autopilot`). **Off:** "autopilot
  off", plan complete, or a stop-set item that is not pre-granted below. Say the state in
  one line on entry and exit.
- **Entry does not skip intake.** Phase 0 (§1) runs once — context, plan, gaps, batched
  questions. Then the loop runs without per-phase asks.
- **Pre-granted by entering autopilot** (state them in the entry line so the user can veto):
  local commits on feature branches; pushing those branches (own name, never a base);
  opening PRs; stacked branches when phase N+1 depends on unmerged phase N; responding to CI
  failures on its own PRs.
- **Git rules still bind** (user/global/project git rules win over this section): check the
  commit identity and `gh` account for the repo once at entry; cut every branch, stacked
  ones included, with `--no-track` from its real base (a stacked PR targets its parent
  branch; retarget after the parent merges); push only with `-u origin HEAD`; PR titles and
  bodies carry no agent attribution and are written for a reader with only the repo.
- **Never granted:** approving or merging any PR, pushing to a base branch (`main`,
  `develop`, `release/*`), deploys, production data, installs, destructive steps (stop set
  2, 4, 5 still stop).
- **PR cadence:** project `CLAUDE.md`/rules first (PR size, stack depth, branch flow);
  default one PR per phase. When the stack hits the project's depth cap (default 3), keep
  building only phases that do not depend on the stack, and say so in the status line.
- **Loop per phase:** worker builds and logs checks → reviewer per the SKILL.md risk table
  → fix wave to the same worker (SendMessage) → conductor gates (ladder Tier 2a, or 3 on a
  risk surface) → commit, push, open PR → phase report → **next phase at once** if it has no
  dependency on an unresolved blocker. A blocked phase parks; independent phases continue.
- **Context ceiling:** at each phase boundary check the conductor context (§4); past the
  ceiling, write the handoff and ask — fresh session continues autopilot from it.
- **End:** one "Ready for you" list — PRs in merge order with links, parked phases and why,
  numbered calls.

## 1. Phase 0 — before the first dispatch

1. Read before acting: project rules, existing plan/docs location, the code the phase
   touches. Spike inline where a fact feeds the contract (real data, a real request).
2. Write the plan to the project's named location (user-named > project `CLAUDE.md` >
   global rule > skill default; state which). Plan = phases, each with: goal, packages,
   owned paths per package, acceptance commands, review depth, what the phase report must
   contain.
3. Write the contract: schemas, API shapes, shared types, ownership map, acceptance rows.
   Commit it (if commits are pre-granted) so workers can cite a sha.
4. Get one independent read of the plan (fresh agent, stronger-or-equal, or the user).
   You do not approve your own plan. Skip it for a plan that reuses an already-reviewed
   pattern; new designs only.
4b. List gaps and assumptions with the check you ran for each; batch the unchecked,
   consequential ones into one question set.
5. Confirm the stop set with the user once (below) — then do not ask again per phase.

## 2. Phase loop (repeat per phase)

```
plan slice → preflight envelopes → dispatch (disjoint first; dependents after)
→ "N workers running; nothing independent left" status line
→ use wait time for read-only scouts / the e2e script
→ receive each report → gate (verification-ladder.md: read logs, Tier 2a; Tier 3 on risk
  surfaces) → integrate (apply hub patches, diff ownership)
→ commit per verified batch, with hashes in the log (if commits are granted; else cite
  the contract and files by path)
→ review per the SKILL.md risk table: Sonnet `high` once per phase for routine code; Opus
  `high` with fresh context and runtime probes per risk-surface package; own read for
  trivia → fix wave → read the fix's check log
→ one full run on the integrated tree → phase report to file → one status line → context
  check (§4) → next phase
```

Rules inside the loop:

- Serialize phases that share files; parallelize only file-disjoint packages.
- One status line per milestone. Silence across three phases is a defect; so is a status
  line per tool call.
- Batch questions: collect non-blocking questions into the phase report's "Your calls";
  ask blocking ones together while unblocked work continues.
- Side requests ("also note X, don't stop") → backlog file, acknowledged in one line.
- Decisions made mid-phase → written to plan/contract the same turn, cited in the report.
- Never restart a server, rebuild an in-use binary, or run installs while another job
  (yours, a worker's, the user's) depends on it. Check first.

## 3. Stop set (canonical — SKILL.md and the rubrics point here)

Stop and ask when one of these is true. Otherwise continue.

1. A commit, push, deploy or PR that was not pre-granted (autopilot pre-grants feature-branch
   commits, pushes and PRs — §0; never merges, base-branch pushes or deploys).
2. A package install or a tool the user has not approved.
3. A product, design or **scope** call with more than one defensible answer and real cost
   to undo (the kind of call process cannot buy). Foreseeable ones are asked in phase 0;
   ones that surface mid-run go to "Your calls" if non-blocking, or are asked — batched —
   if blocking.
4. An action only the human can perform (permission dialog, physical device, account).
5. Destructive or irreversible steps: deleting data, rewriting published history, touching
   production.
6. A contradiction between the user's instruction and reality that survived one
   reconciliation attempt.
7. The failure chain is exhausted on a package: attempt → sharpened retry → escalated and
   halved → still failing.
8. A usage-limit notice: finish only what is genuinely a few steps, write the handoff, say
   that background agents keep running.
9. Context at ~80%: this is a pause, not a question — write the handoff (§4), tell the
   user, stop.
10. Context past the cost ceiling at a task or phase boundary (§4): write the handoff, then
   ask — fresh session, `/compact`, or continue. The user may continue; ask again only at
   the next ceiling step.

Not a stop: a question the code or docs already answer; a style choice with a repo
convention; a flaky test (re-run); a single worker failure (chain); a side request (backlog).

## 4. Context ceiling and handoff file

**Ceiling.** Cost grows with context on every call (in the field ~80% of conductor spend
was cache reads at 400–800K). Baseline = context at the session's first call (system,
rules, CLAUDE.md, skills; ~60–85K measured). Ask at a task or phase boundary past ~2.5×
baseline; mid-task past ~3.5×. The first time in a project, offer to record a project
ceiling in its `CLAUDE.local.md` (user picks the number); a recorded ceiling wins. 80% of
the window stays the hard quality stop (item 9).

**Handoff file** (write before stopping early, at the ceiling, and at ~80% context):

```
# Handoff — <date time> — <phase N of M>
Standing constraints (user's words, verbatim): …
State: what is merged (shas), what is in flight (agent, package, last known status),
       what is verified vs reported.
Where things are: plan, contract, backlog, phase reports, scratch (paths).
Not in context any more: <list what you know you lost>.
Next command: <the exact next step a fresh session runs>.
Open calls for the user: numbered.
```

After a compaction or a model switch, the *first* action is to read this file and the
plan from disk, then say what is no longer in context. The Fable→Opus handoff that worked
without re-explanation had exactly this: constraints verbatim, contract and backlog in the
repo, next command named.

## 5. Phase report template (to file; one-line pointer to the user)

```
**<Phase N: headline in one line — what is now true>**
What exists: <paths, one line each>
Real run: <numbers on the user's own data / the actual command and its observed output>
Built / tested / deployed / verified-against-real: <state each separately>
Not exercised yet: <explicit list>
Decisions written: <where>
Your calls:
  1. <what you saw → what happens → why it matters → fix → size → recommendation>
  2. …
Next: <phase N+1 in one line, or "blocked on 1 above">
```

Keep it terse; the praised reports were a screen long. Decision items are self-contained
(no bare ids); one numbering scheme for the whole run.

## 6. Consolidating N agent reports

1. Table every claim: claim · source agent · tag (verified / reported / inferred) · oracle
   run · result.
2. Dedupe by claim, not by wording.
3. Disagreement between agents = a finding. Resolve with an oracle, not by preference or
   by averaging; record which side was overstated and why.
4. Sample every audit: 5–8 "met" rows against the code; count rows vs the scorecard; run
   the mechanical checker if one exists. One failed sample → re-dispatch the audit with the
   miss appended.
5. Pin the commit each report was produced against. If the tree moved, re-verify citations
   — never offset line numbers.
6. Promote to the plan or doc only `verified` rows; carry `reported` rows with their tag.

## 7. Final report (to the user)

- Outcome first, one line.
- What could not be verified, and why (blocked oracle, no access, out of time).
- Paths: plan, contract, phase reports, handoff.
- What was left out of scope, and whose call it is.
- Open questions, numbered, self-contained.
- No restatement of the work; no closing offers.
