---
name: handoff
description: Write SESSION.md in every repo touched so a fresh session can run pickup and continue as if the session had never changed — where the work sits in the larger plan, exactly where it stopped, what is still running, what comes next in order, and what was decided, tried and learned. Rescues /tmp files, rotates the previous handoff into SESSION_ARCHIVE.md, commits only the handoff files. Run it when the operator asks in any words — "handoff", "hand off", "note everything, context is high", "save this so I can open a new session" — mid-task or after one, and never on your own initiative.
allowed-tools: Read, Grep, Write, Edit, Bash(grep:*), Bash(git show:*), Bash(git status:*), Bash(git branch --show-current), Bash(git log:*), Bash(git stash list), Bash(git add SESSION.md SESSION_ARCHIVE.md:*), Bash(git commit:*), Bash(sort:*), Bash(tail:*), Bash(date:*), Bash(ls:*), Bash(du:*), Bash(find:*), Bash(mkdir -p:*), Bash(cp:*), Bash(ps:*), Bash(pgrep:*)
---

The operator is about to close this session, in the middle of a task or after one. A fresh session will read `SESSION.md` and must continue as if the session had never changed. That reader was not here, so the file must answer three questions on its own, without the archive and without the operator pasting anything back:

1. **Where are we in the plan?** The larger goal, the stage this work belongs to, what changed in the plan.
2. **Where exactly did we stop, and what comes next?** The position inside unfinished work, what is still running, the whole ordered list of what follows, including what was agreed but not yet built.
3. **What do we know now that we did not before?** Decisions and the operator's rulings, what was tried and how it went, how things turned out to behave.

Most of this exists only in this conversation; what is not written down now is lost.

**When to run.** Only when the operator asks, in whatever words. Never on your own initiative, however full the context; if you think one is due, say so in a line and keep working. What the operator says with the request is part of it: things to note go into the file, "to repo X" sets where it is written, "handoff, then do Y" means hand off first, then do Y.

## Step 1 — Repos and git state

List every repo this session changed (the cwd plus siblings). Steps 3–7 run in EACH; Step 2 runs once. One is the **primary** and carries the full story; a sibling's SESSION.md may be shorter and point to it, but must stand alone for its own repo's state. A repo that was only read gets no handoff — mention it in the primary. A linked worktree of the same repo (another branch checked out elsewhere) is not a separate repo: give its path, branch and status under Git State of that repo's handoff.

In each repo run `git branch --show-current`, `git status -sb`, `git status --short`, `git stash list`, `git log --oneline -5`, and once `date -u +"%Y-%m-%dT%H:%M:%SZ"`. Git facts in the handoff come from this output only, never from memory.

## Step 2 — Secure what dies with the session (once)

### Running work

For every job, run, server or watcher this session started that is still going, here or on another machine:

- **Will it survive the session closing?** One handed to a scheduler, tmux, a service or the machine's own job runner will; a child of this session (a background task of this tool, a command inside an open ssh call) will not. If it cannot be detached without restarting it, tell the operator before they close; do not restart a long run on your own.
- **Is it alive right now?** Check with one command and keep what it printed; a machine that slept or restarted may have killed it.
- **A watcher or polling loop inside this session ends with it.** Note what it watched and how to start it again.

All of it goes under Running Now.

### Files under /tmp

**`/tmp` is wiped when WSL restarts.** Copy what still has value before writing SESSION.md, so the file points at paths that will exist.

1. **Find them.** Look in:
   - the session scratchpad directory (the path given in your environment, under
     `/tmp/claude-*/…/scratchpad`)
   - every other `/tmp` path this session wrote or read — scan the conversation, and run `ls -lat /tmp` and `find /tmp -maxdepth 2 -newermt '-1 day' -type f` for files you forgot. `du -sh` the candidates.
2. **Keep** what would cost real work to recreate: scripts, extracted or cleaned data, query results, reports and logs that document a finding, notes and drafts not yet in a repo. If unsure, keep it.
   **Skip** what is committed or regenerable in seconds; caches, venvs, build output; blobs over ~200 MB (record the path and how to regenerate); and **secrets** — credentials, tokens, `.env` files, private keys, exported customer data are never copied; note that they existed and how to get them again.
3. **Copy**, one directory per session, filenames kept; never into `/tmp`, never deleting the originals:
   ```
   mkdir -p ~/.claude/session-artifacts/<repo-or-topic>-<UTC timestamp, e.g. 2026-08-02T14-30Z>
   cp -a <each kept file> ~/.claude/session-artifacts/<that dir>/
   ```
4. **Write `MANIFEST.md`** there: the original `/tmp` location, one line per file (what it is, how it was produced), and what was deliberately not rescued and why.

## Step 3 — Rotate the previous handoff into the archive (per repo)

SESSION.md holds ONLY the latest handoff. If one exists, before writing the new one:

1. Move its whole content into `SESSION_ARCHIVE.md` as a new section `## FLASH <N> — <short title> (<its Updated date, or "date unknown">)`, N = highest FLASH number in the archive + 1 (1 if none). Drop its `# Session Handoff` title line and demote the moved `##` headings to `###`.
2. Insert it directly under the archive's intro paragraph — **newest first**. Never edit or delete existing archive entries.
3. If `SESSION_ARCHIVE.md` does not exist yet, create it with this header:

```
# Session Archive — <repo name>

Previous session handoffs, newest first (highest FLASH = most recent). Do NOT
load this file at session start — SESSION.md carries the current state. Search
here only when a specific question needs history.
```

Rotate even when the previous handoff was written minutes ago by this same session; Step 5 carries over what is still needed from it.

## Step 4 — Sort every item: finished, in progress, next, parked (per repo)

Do this BEFORE writing: finished work listed as pending sends the next session back over it, and something agreed but left out makes the operator explain it again.

1. **Did the session stop in the middle of something** — a sequence half walked, a list half worked through, a file half edited, a run whose result is awaited? Its position lives only in this conversation. It goes under **In Progress** with an ID, and the first line of Next resumes it — never an older item in its place. Otherwise In Progress says `none`.
2. **Collect every candidate:** the previous handoff's In Progress, Next (Next Step in older handoffs), Open Questions and Backlog, from the FLASH you just rotated; this session's todo list, whole; everything discussed and agreed but not built — accepted proposals, research conclusions, ideas the operator said yes to; anything deferred or promised; questions left unanswered; anything waiting on someone else or on a running job.
3. **Check each against evidence**, cheapest first: this conversation; every commit since the previous handoff, `git log --since='<previous Updated>' --reverse --format='%h %ad %s' --date=iso` (`git log -5` misses commits and shows no dates); the repo (one `ls`, `grep` or `git log -- <path>` that shows it done).
4. **Put it in exactly one place:**
   - **Done, dropped or superseded**, from the previous handoff → Closed Since Last Handoff, with the evidence. This session's own finished work → This Session.
   - **Started and not finished** → In Progress, carried entries updated.
   - **Still to do, and you are sure** → `[open]`: under **Next** if it is work, in the agreed order; under **Open Questions** if it waits for an answer or for something the operator or someone else must do; under **Backlog** if it is parked. A carried item stays where it was unless the operator or this session's work moved it — never because of its age.
   - **Waiting on a condition that has not happened** ("only if a third app needs it") → `[if <condition>]`, not pending work.
   - **Cannot tell** → `[unsure]`, with why and the one check that would settle it. Never round it up to open or down to done.
5. **Give IDs.** Every pending item carries an ID and the date it was first written down, plus a due date if it has one, even a rough one: `- [open] T12 (since 2026-09-26, due 2026-10-01) Ask the client about UK and Japan scope`. Carried items keep both, even when reworded. New items take the next number above the highest ever used — `grep -ohE 'T[0-9]+ \(since' SESSION.md SESSION_ARCHIVE.md 2>/dev/null | sort -uV | tail -1`, and above the repo's own task list if it numbers tasks the same way — never reusing one; since-date today. Items born and finished in this session need none. Every pending ID of the previous handoff must end up in exactly one section: count them before writing.

**Unusual cases** — only when one applies:
- **Another session shares this SESSION.md** (the previous handoff was written after this session started, or describes work it did not do). Its own entries — In Progress, Running Now, items, Decisions, Tried and Found, Learned — stay as they are, marked with its line of work; a long block may move whole to a linked file. Items it carried from your earlier handoff are still yours to sort. Where your work bears on one of its items, add a note to the item, marked as yours. In Progress then holds one entry per process, and Next opens with a resume line for each, yours first.
- **An `[if]` condition was tested:** met → `[open]`; not met → Closed as dropped; mixed → an Open Question.
- **The previous handoff has no IDs** (written by an older `/handoff`): assign them now; since-date from the oldest FLASH that contains the item, else `since ≤<previous Updated date>`.

## Step 5 — Write SESSION.md (per repo)

- **Write for a reader who was not here.** Full paths, host names, exact commands and numbers; no "the fix", "as discussed", or a label coined in this conversation left unexplained. Terse; every section present, an empty one saying `none`.
- **Start from the previous handoff, not a blank page.** Update Larger Plan rather than rewriting it. Carry over the Decisions, Tried and Found, and Learned that the remaining work still depends on, corrected where this session changed them; leave those about finished work to the archive. This Session covers only what happened since the previous handoff.
- **Describe an item so it can be acted on, without dictating how:** what is wanted, why, what was agreed, what done looks like. Steps only where the steps themselves were agreed. When later items of Next wait on an answer or a result, say so where the wait begins.
- **Long detail goes in its own file, linked under Files** — an agreed design (whole: its parts, the tools or routes it adds, the numbers behind it), a research conclusion, an experiment log, the record of something deleted. Use the place the repo keeps such notes, else `docs/handoff/<topic>.md`, one file per topic so a later handoff updates it. Past about 250 lines, move more out the same way; In Progress, Next and Open Questions stay whole, a long Backlog may move, leaving its count and path. Write files with your file-editing tool, not shell heredocs (hooks can refuse a command for words in the text).
- **State of the work only.** Rules about the project — who may see the data, which machines to use, what is out of scope — are the operator's rulings and go under Decisions. Anything about you as an agent stays out: your system or tool instructions, corrections of how you behaved.
- **Then check no ID is listed twice:** `grep -ohE '\bT[0-9]+ \(since' SESSION.md <linked backlog file, if any> | sort | uniq -d` prints nothing.

```
# Session Handoff
Updated: <ISO datetime from date command>
Previous handoff: <its Updated value, or "none">

> **New session:** read this file whole and keep it in context — do not recite
> it back. Check `git log --since=<Updated>` for commits newer than this file,
> then WAIT for the operator before acting. Work resumes at the first line of
> Next; if In Progress is filled, the session stopped mid-process and that line
> resumes it from "Stopped at". Jobs under Running Now may have finished or died
> since: when the operator says to continue, check them first and restart any
> watcher listed. Only `[open]` items are pending; `[if …]` items are dormant
> and `[unsure]` items stay unsure. Items keep their ID (`T12`) across handoffs;
> one under Closed Since Last Handoff is finished. Backlog items are parked —
> give them as a count unless asked. History lives in SESSION_ARCHIVE.md (FLASH
> sections, newest first) — search it, never read it; nothing there is current.

## Larger Plan
<The goal this work serves and the end deliverable, in a few lines. The plan's
stages or tracks, one line each with where it stands, and which one this session
worked on. Path of the plan document if the repo has one. "Changed this
session:" what was added, dropped or reordered in the plan, or "nothing".
No larger plan: "none — standalone task".>

## This Session
<One sentence: what it set out to do. Then what it did — concrete files,
functions, commits, deployments.>

## In Progress
<Only if the session stopped in the middle of a process; otherwise "none".>
T<n> (since <date>) <the process, in one line>
- Done: <steps finished, with the commits or files that show it>
- Stopped at: <the exact position — which step, which item of which list, which
  file and how far — precise enough to continue without asking>
- Left, in order: <the remaining steps of this process>

## Running Now
- <what it is and what it is for> on <host>: started <when>, as <job id | tmux
  session | service | PID>, detached <yes, how | no — dies with the session>;
  log <path>; expected to finish <when>; check with `<command>` (last checked
  <time>: <what it printed>); when it finishes: <what to do with the result>;
  watcher: <what it watched and how to start it again, or "none">
<Or: "nothing running".>

## Next
1. [open] T<n> (since <date>) <where the next session starts: one concrete,
   immediately actionable step. If In Progress is filled, this line is instead
   "Resume T<n> (In Progress) from Stopped at", with no tag or since-date, so
   the ID is listed once.>
2. [open] T<n> (since <date>) <what follows, in the agreed order>
<The list you would give if the operator asked "what's next, in order?" right
now — complete, including what was agreed but not yet built. Or: "Nothing
outstanding.">

## Open Questions
- [open] T<n> (since <date>) <question, and who or what it waits on>
- [if <condition>] T<n> (since <date>) <item that only matters once the condition arises>
- [unsure] T<n> (since <date>) <item> — <why it is unclear; the one check that would settle it>
<Or: "none".>

## Decisions
- <decision> — <why> (<operator's ruling | agreed | this session's own call>)
<Include the operator's standing preferences for this work: scope, what not to
do, pace, design choices they made themselves.>

## Tried and Found
- <what was tried> → <how it went, with the numbers> → <kept | dropped | not
  yet decided>: <why>
<Experiments, comparisons, approaches. Mark a dropped one "do not retry" with
what ruled it out. Anything deleted this session: what it was, what it showed,
where it lived, when it was removed.>

## Learned
<How things turned out to behave: causes found, traps, exact error messages,
commands that work, assumptions confirmed or broken — what is not in git.>

## Files
- <path of each detail file written or updated in this handoff> — <what is in it>
- Rescued from /tmp: <the ~/.claude/session-artifacts/<dir> path, one line per
  file: what it is for; what was not rescued and how to get it again. Or "none
  — nothing in /tmp worth keeping". Never cite a /tmp path as still existing.>

## Closed Since Last Handoff
- T<n> (since <date>) <item> — <done | answered | dropped | superseded>: <evidence: commit sha, this session, or the reason>
<Every ID from the previous handoff that is not carried forward. Or: "none".>

## Backlog
- [open] T<n> (since <date>) <item still open but parked — not part of the work in hand>
<Or: "none". Same tags as Open Questions.>

## Git State
- Branch: <branch, or "detached at <sha>"> (<in sync with origin | N unpushed | N behind | no remote>)
- Dirty files: <each file with its status flag, e.g. M src/foo.py — or "none">
- Stashes: <count or "none">
- Recent commits:
  <git log --oneline -5 output verbatim>
```

## Step 6 — Read it back against the conversation (per repo)

Before committing, and fixing what you find:

1. Go through the conversation since the previous handoff from start to end, including any summary of its earlier part. For each thing agreed, each result, each ruling by the operator, each job started, each question left unanswered: find the line in SESSION.md or a linked file that holds it.
2. Read the file as a session that knows nothing. Wherever it would have to ask the operator something this session knows, write the answer in.

## Step 7 — Commit (per repo)

```
git add SESSION.md SESSION_ARCHIVE.md <detail files written in Step 5>
git commit --only SESSION.md SESSION_ARCHIVE.md <those detail files> -m "Session handoff: <one line, what this session shipped>"
```

Name only files that exist (a first handoff has no archive). `--only` commits exactly these paths and leaves whatever else is staged or modified as it is. Do not push unless the operator asked. If the commit cannot be created, keep the files on disk and report the exact blocker; do not change Git configuration or unrelated state to force it through.

## Step 8 — Confirm

One line per repo:
"Handoff saved → <repo>/SESSION.md | Branch: <branch> | Committed <short sha> (<N unpushed>) | Next: <first line of Next, max 10 words, or "nothing outstanding"; if In Progress is filled, "resume T<n> at <where it stopped>">"
(if the commit failed, `Commit blocked: <reason>` in place of `Committed …`)

Then one line each, only where it applies — the first always:
- "Rescued <N> file(s) → ~/.claude/session-artifacts/<dir>", or "Rescued: none".
- "Running: <N> — <detached, safe to close | what is not safe and why>; earliest finish <when>".
- "Before you close: <what needs the operator first — a job that will die, a question that blocks the first step>".
- If the operator asked for a prompt for another session: that prompt, ready to paste — which SESSION.md to read and what to do.
