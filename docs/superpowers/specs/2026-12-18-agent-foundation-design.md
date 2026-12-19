# Agent foundation: rulebook, memory and learning intake

Date: 2026-12-18
Status: draft for owner approval

## Why

The owner wants agents that eventually run money-making work (short-form video
accounts and websites) with as little hands-on time as possible. Two weeks of
trying produced lots of output (about 40 calculator pages, 45 personalized demo
sites) but no revenue, and a steady stream of "do this, no, do that" from the
agents. Background check-ins cost money four times a day without building
anything.

The root cause is the foundation, not the wording of requests:

- Every agent session starts with no memory. Nothing tells it the goal, what
  was already tried, or what is off-limits, so each one re-plans from scratch.
- The "learning" inbox of Instagram links was never readable by the agents, so
  nothing was learned.
- There is no single current focus, so new ideas keep replacing old ones before
  any of them is finished or tested.

The owner said nothing should be built on top until the foundation is solid.
This design is that foundation only. Choosing and running a money path comes
after it.

## Goals

1. Any new agent session picks up the plan where the last one left off, without
   the owner re-explaining anything.
2. One current focus at a time. New ideas are captured, not acted on, until the
   owner promotes one.
3. The owner can share a video or page link from their phone in a few seconds,
   and the lesson in it ends up in a playbook the agents actually read.
4. Spending is visible and bounded: nothing runs on a schedule unless the owner
   approved it.

## Non-goals

- Picking the money path, making videos, or building sites (next phase).
- Creating social media accounts or getting them monetized (needs the owner's
  identity; cannot be automated).
- A multi-agent orchestration framework.

## Anti-goals (failure even if it "works")

- Bulk-created or bot-run social accounts, or automated mass replies. These
  break platform rules and end in bans that can take real accounts with them.
- A rulebook that grows so long that agents skim it, or that agents rewrite
  their own rules without the owner seeing it.
- A learning pipeline that costs more to run than it is worth (e.g. a frequent
  schedule that mostly finds nothing new).

## Approaches considered

| Approach | Trade-off | Verdict |
|---|---|---|
| **A. Rulebook files in a repo** (a `CLAUDE.md` that Claude Code loads automatically at the start of every session, plus a few plain files for playbook, log and ideas) | Zero cost, always loaded, versioned so the owner can see every change. Needs a repo the sessions open. | **Picked** |
| B. Notes app or online doc as memory | Easy for the owner to read, but not loaded automatically; agents have to remember to open it, which is exactly what failed with the inbox. | Rejected |
| C. Orchestration framework with many specialist agents | Looks like "a system", but more agents with no shared memory multiplies the drift and the cost. | Rejected for now; revisit once A works |

The owner asked Claude to choose ("tell me what to do"); A is Claude's
recommendation, accepted by the owner in conversation.

## Design

### 1. Where it lives

A folder of plain files in a GitHub repo that every working session opens.
(Open question for the owner: see "Decisions for the owner".)

```
CLAUDE.md          the rulebook, loaded automatically every session
ops/focus.md       the one current focus and its 30-day goal
ops/playbook.md    lessons learned, by topic
ops/ideas.md       backlog of new ideas, not acted on
ops/log.md         one short entry per session, newest first
```

### 2. The rulebook (`CLAUDE.md`)

Short: aim for under 100 lines. Sections:

- **Owner and goal.** Who the owner is, the long-term goal (income from video
  and web work with minimal owner time), and that the owner wants to be told
  what to do, not handed choices.
- **Start of every session.** Read `ops/focus.md`, the last 5 entries of
  `ops/log.md`, and the playbook topics that match the task.
- **Work rules.**
  - Work only on the current focus. If something else looks better, add it to
    `ops/ideas.md` with one line on why, and keep going.
  - Finish one thing before starting the next.
  - If blocked by something only the owner can do, say exactly what it is, once,
    and how long it takes them. Do not change the plan to route around it.
  - Never create schedules, recurring tasks or paid services without the
    owner's explicit yes in that session.
- **Off-limits.** Bulk or bot-run social accounts, automated mass replies,
  pretending to be a real person or business, anything that breaks a platform's
  rules.
- **End of every session.** Add a log entry (below). Changes to `CLAUDE.md`
  itself are proposed to the owner, never made silently.

### 3. Focus (`ops/focus.md`)

```
Current focus: <one line>
Why this one: <one line>
30-day goal: <a number that can be checked, e.g. first sale, 1,000 views>
Started: <date>   Check date: <date>
Owner's part: <what the owner does, and how many minutes a day>
```

Only the owner changes the focus (an agent may propose a change at the check
date, with the log as evidence). Until the next phase picks a focus, it reads
"Foundation: set up rulebook and learning intake".

### 4. Log (`ops/log.md`)

Newest first, at most 5 lines per entry:

```
## 2026-12-18
Did: ...
Result: ... (shipped / blocked / abandoned, and why)
Spent: rough session length or "scheduled run"
Next: the single next step
```

### 5. Playbook (`ops/playbook.md`)

Grouped by topic (Video, Web design, Security, Money, Other). Each lesson:

```
- <the lesson, one sentence, written as something to do>
  Source: <link>  Added: <date>  Tried: not yet / worked / didn't work
```

Lessons with "didn't work" after trying stay, so the same idea isn't retried.
When a topic passes about 30 lessons, an agent proposes a merged, shorter
version for the owner to approve.

### 6. Learning intake (replaces the notes inbox)

**How the owner adds a link:** share the video or page from their phone by
email to themselves with the subject starting `LEARN` (any app can share to
email). Optionally add a sentence about what they liked, and attach
screenshots: they are read even when the video itself can't be, so they are
the most reliable part of an entry. Gmail is already
connected to Claude for this account.

**How it gets processed:** on demand, when the owner (or a session working on
the focus) says "process the learning inbox". No schedule by default (Goal 4).
For each unprocessed `LEARN` email:

1. Get the content: the page text, or for a video its transcript, caption and
   description (and key frames if the tool supports it).
2. Write 1 to 3 lessons into `ops/playbook.md` in the format above, skipping
   ones already there.
3. Label the email `learned` (or `unreadable` with the reason) so it is never
   processed twice.
4. Add one log entry summarizing what was learned.

**Getting at videos:** this cloud environment currently blocks Instagram,
TikTok and YouTube. Before building the intake, a short throwaway test
confirms one working way to read them: a tool such as Agent Reach, or yt-dlp
for transcripts, plus allowing those sites in the environment's network
settings (the owner approves that change). If a platform can't be read
reliably, the intake still works for everything else and marks those links
`unreadable` instead of failing silently.

### 7. Cost guardrails

- No scheduled tasks exist after setup unless the owner turns one on.
- Every log entry notes whether it was a scheduled run.
- Optional later: one weekly "process inbox and summarize" run, only if the
  owner asks for it.

## Done means

- A fresh session, given only "continue", reads the focus and log and states
  the correct next step without the owner explaining anything.
- A `LEARN` email with a web page produces a playbook lesson and a `learned`
  label; one with an unreadable video gets `unreadable` and a log note.
- The scheduled tasks list is empty, or contains only ones the owner chose.

## Decisions for the owner

1. **Public or private.** `earner-sites` is a public repo and is also the live
   website. Rulebook, plans and log there can be read by anyone. Recommended:
   a new private repo (e.g. `earner-ops`) for the rulebook and ops files, opened
   in every session alongside whichever project is being worked on.
2. **Link sharing by email** with a `LEARN` subject: OK, or is there a way of
   sharing from the phone that's easier for you?

## Left to the builder

- Exact wording of the rulebook within the sections above.
- Which video-reading tool, based on the throwaway test.
- Gmail label names.

## Already done / outside this design

- The two existing scheduled tasks ("Morning brief", "Check-ins") could not be
  paused by an agent; the owner switches them off at claude.ai/messages →
  Settings → Notifications (in a computer browser).
