# Roadmap: Sprint 6

Sprint 6: **Roadmap** | [Task graph](Task-Graph-Sprint-6) | [Review groups](Review-Groups-Sprint-6)

Sprint dates: Fri 13 Nov to Fri 20 Nov 2026, 9AM. Last updated: 2026-11-15.

## Sprint goal

> **Finish and fix what M2 left open, and keep group sessions usable offline. Statistics only if we have time.**

We are still far from the final milestone, so this Sprint is a slightly slower one: polish, bug fixes and improvements rather than new features. Offline counts as an improvement. If we start a new feature, it is statistics (decided with Steven, PO, on 15 Nov).

Each person needs **2 significant PRs** (over 100 lines) and **2 significant reviews** per Sprint.

## The themes

### 1. Fix and polish (main theme)

Group sessions, the calendar and the dashboard work fully and show the right data: no placeholders, no "Unknown host", no filter surprises.

| Task | Owner | Depends on |
|---|---|---|
| #300 Unique username in the profile (fixes "Unknown host") | Arthur | |
| Edit my username in Settings (new) | Arthur | #300 |
| #299 Missing filter rows in the sheet | Loïs | |
| Show progress on join and leave (new) | Loïs | |
| #304 Group sessions in the Calendar | Steven | (in review) |
| Show who joined a group session (new) | Steven | #300 for real names |
| #71 Sessions on the dashboard (replaces the empty list) | Daniel | #303 (done) |
| #310 My location on the map | Daniel | |
| #77 Current session on the dashboard | Yuhan | #71 (start with a fake) |
| #311 Extract the top app bars | Tudor | (in review) |
| #303 Combine events and joined sessions | Tudor | (done) |

### 2. Offline

The app stays useful without a connection.

| Task | Owner | Depends on |
|---|---|---|
| #234 Preferences offline | Yuhan | (in review) |
| #305 Cached group sessions offline | Maria | |
| #306 Block group session actions offline | Maria | #305, join and leave progress |

### 3. Two extra tasks, for whoever finishes first

16 tasks in total: 2 per person, plus these two once your own are ready for review.

| Task | Theme | Suggested | Depends on |
|---|---|---|---|
| #76 Compute weekly study statistics | Statistics (the one new feature) | Tudor | #303 (done) |
| #75 Show weekly stats on the dashboard | Statistics | Daniel | #76, #71 |

### Small fixes, for anyone

Under 100 lines, so they do not count as a significant PR, but they are good for a slower Sprint and give everyone something to review.

| Fix | Where |
|---|---|
| Delete the unused `SessionPlaceResolver` and `groupByRoom` | `RoomSessions.kt:28` |
| TalkBack does not say whether List or Map is selected | List/Map switch, `GroupSessionScreen.kt` |
| #280 (Yuhan) has waited for a review since 12 Nov | needs a reviewer and a linked issue |
| Distance filter keeps sessions it cannot place (old data only); "m"/"km" not in strings.xml | `GroupSessionsViewModel.kt:531`, `:592-594` |
| #111 CI flakiness, #128 profile error message, #209 double "Save" test | see each issue |

## Timeline

Tasks that others wait for are in red: open them early.

```mermaid
gantt
  dateFormat YYYY-MM-DD
  axisFormat %a %d
  todayMarker off
  section Fix and polish
    303 Combine events and sessions      :done, p1, 2026-11-13, 2026-11-15
    300 Unique username                  :crit, p2, 2026-11-13, 2026-11-17
    304 Sessions in the Calendar         :active, p3, 2026-11-13, 2026-11-17
    311 Extract top app bars             :active, p4, 2026-11-13, 2026-11-17
    310 My location on the map           :active, p5, 2026-11-13, 2026-11-17
    71 Sessions on the dashboard         :crit, p6, 2026-11-15, 2026-11-18
    299 Missing filter rows              :p7, 2026-11-15, 2026-11-17
    Join and leave progress              :p8, 2026-11-16, 2026-11-18
    Who joined a session                 :p9, 2026-11-16, 2026-11-19
    Edit my username                     :p12, after p2, 2026-11-19
    77 Current session                   :p11, 2026-11-16, 2026-11-19
  section Extra
    76 Weekly statistics                 :x1, 2026-11-17, 2026-11-19
    75 Stats on the dashboard            :x2, after x1, 2026-11-19
  section Offline
    234 Preferences offline              :active, o1, 2026-11-13, 2026-11-17
    305 Cached group sessions            :crit, o2, 2026-11-15, 2026-11-17
    306 Block actions offline            :o3, after o2, 2026-11-19
  section Deadlines
    All PRs ready for review (08:45)     :milestone, m1, 2026-11-19, 0d
    Sprint review                        :milestone, m2, 2026-11-20, 0d
```

Key dates:
- **Mon 16 Nov:** everyone uses the app for 30 minutes and opens an issue (label `bug`, with a screenshot) for each problem found. These feed the small fixes and Sprint 7.
- **Tue 17 Nov:** #300, #305 and #71 ready for review, since other tasks build on them. Until then, the tasks that depend on them use a fake.
- **Thu 19 Nov, 08:45:** every PR is ready for review (24 hours before the Sprint ends, or it does not count for this Sprint).
- **Fri 20 Nov, 08:45:** Sprint ends; reviews and merges are done.

## What we want to show at the Sprint review

1. Group sessions and profile: real host names, editing my username, the participants list, every filter row, join and leave show their progress, and the map shows my location.
2. Calendar: joined group sessions appear next to my events.
3. Dashboard: today's sessions and the current session instead of an empty card.
4. Turn on airplane mode: cached group sessions are still listed, and join, leave, create and edit say "you're offline" instead of hanging.

## Not in this Sprint

Kept in **Tasks planned** for Sprint 7:

| Task | Why it waits |
|---|---|
| Weekly statistics screen, post-session feedback | Statistics start with #76 and #75 this Sprint |
| #97 Profile picture | New feature with a new dependency (Firebase Storage) |
| #273 Keep host names fresh | Only matters once people rename themselves, after the username edit ships |
| Profile offline (#293) | Firestore already serves a cached profile offline; test it at the bug bash first |
| #233 Server-side group session filtering | Would conflict with #305 in the same repository |
