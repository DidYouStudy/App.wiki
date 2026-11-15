# Roadmap: Sprint 6

Sprint 6: **Roadmap** | [Task graph](Task-Graph-Sprint-6) | [Review groups](Review-Groups-Sprint-6)

Sprint dates: Fri 13 Nov to Fri 20 Nov 2026, 9AM. Last updated: 2026-11-15.

## Sprint goal

> **The app works day to day: the dashboard shows real data, group sessions keep working offline, and group sessions and the calendar feel finished.**

PO priorities (Steven, 15 Nov): offline, wire the dashboard, fix and polish group sessions (and the calendar if needed). Every task in this Sprint serves one of these three themes. Anything else waits for Sprint 7.

From M3, each person needs **2 significant PRs** (over 100 lines) and **2 significant reviews** per Sprint: 14 tasks for 7 people.

## The three themes

### 1. Offline

The app stays useful without a connection.

| Task | Owner | Depends on |
|---|---|---|
| #234 Preferences offline | Yuhan | (in review) |
| #305 Cached group sessions offline | Maria | |
| #306 Block group session actions offline | Maria | #305 |

### 2. Wire the dashboard

The dashboard stops showing placeholders.

| Task | Owner | Depends on |
|---|---|---|
| #71 Weekly sessions on the dashboard | Daniel | #303 (done) |
| #77 Current session on the dashboard | Yuhan | #71 (start with a fake) |
| #76 Compute weekly study statistics | Steven | #303 (done) |
| #75 Show weekly stats on the dashboard | Daniel | #76, #71 (start with a fake) |

### 3. Polish group sessions and the calendar

The features built for M2 are complete and show the right data.

| Task | Owner | Depends on |
|---|---|---|
| #304 Group sessions in the Calendar | Steven | #303 (done), in review |
| #300 Unique username in the profile | Arthur | |
| Show who joined a group session (new) | Arthur | #300 for real names |
| #299 Missing filter rows in the sheet | Loïs | |
| #273 Keep host names fresh | Loïs | |
| #310 My location on the map | Daniel | |

### Foundations

Shared code that the themes build on.

| Task | Owner | Depends on |
|---|---|---|
| #303 Combine events and joined sessions | Tudor | (done) |
| #311 Extract the top app bars | Tudor | (in review) |

## Timeline

Tasks that others wait for are in red: open them early.

```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %a %d
  todayMarker off
  section Foundations
    303 Combine events and sessions      :done, f1, 2026-11-13, 2026-11-15
    311 Extract top app bars             :active, f2, 2026-11-13, 2026-11-17
  section Offline
    234 Preferences offline              :active, o1, 2026-11-13, 2026-11-17
    305 Cached group sessions            :crit, o2, 2026-11-15, 2026-11-17
    306 Block actions offline            :o3, after o2, 2026-11-19
  section Dashboard
    71 Weekly sessions                   :crit, d1, 2026-11-15, 2026-11-18
    76 Weekly statistics                 :crit, d2, 2026-11-16, 2026-11-17
    77 Current session                   :d3, 2026-11-16, 2026-11-19
    75 Stats on the dashboard            :d4, after d2, 2026-11-19
  section Group sessions and calendar
    304 Sessions in the Calendar         :active, g1, 2026-11-13, 2026-11-17
    300 Unique username                  :crit, g2, 2026-11-13, 2026-11-17
    Who joined a session                 :g3, 2026-11-16, 2026-11-19
    299 Missing filter rows              :g4, 2026-11-15, 2026-11-18
    273 Fresh host names                 :g5, 2026-11-17, 2026-11-19
    310 My location on the map           :active, g6, 2026-11-13, 2026-11-17
  section Deadlines
    All PRs ready for review (08:45)     :milestone, m1, 2026-11-19, 0d
    Sprint review                        :milestone, m2, 2026-11-20, 0d
```

Key dates:
- **Tue 17 Nov:** #76, #305 and #300 ready for review, since other tasks build on them. Until then, the tasks that depend on them use a fake.
- **Thu 19 Nov, 08:45:** every PR is ready for review (24 hours before the Sprint ends, or it does not count for this Sprint).
- **Fri 20 Nov, 08:45:** Sprint ends; reviews and merges are done.

## What we want to show at the Sprint review

1. Open the app: the dashboard shows today's sessions, the current session and this week's statistics.
2. Group sessions: the filter sheet has every row, cards show real host names, the participants list opens, and the map shows my location.
3. Calendar: joined group sessions appear next to my events.
4. Turn on airplane mode: cached group sessions are still listed, and join, leave, create and edit say "you're offline" instead of hanging.

## Not in this Sprint

Kept in **Tasks planned**, for Sprint 7 or for anyone who finishes early:

| Task | Why it waits |
|---|---|
| Weekly statistics screen | The dashboard card comes first |
| Post-session feedback (store and prompt) | Needs a PO decision on what to record |
| Edit my username in Settings, #97 profile picture | Profile and Settings are not a priority this Sprint |
| #233 Server-side group session filtering | Would conflict with #305 in the same repository |
| #111 CI flakiness | Small; pick it up when the CI fails |
