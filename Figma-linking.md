# Needs a Figma MCP connection 

# Checking UI work against Figma

Run this check on any change that adds or modifies a screen, a composable the user sees, or navigation. The PR template has a "UI matches Figma" checkbox, and this is how you earn the right to tick it. Skip it for changes with no UI.

## The design file

- **File:** DidYouStudy wireframes, file key `6Gggv7H9nuavBmqqvplxkD` (link in `README.md`).
- **Structure:** one page, `Wireframe` (`0:1`), split into sections by user flow. Every screen is a 360×800 frame.
- **Fidelity:** it is a **wireframe**. It fixes structure, content, states and navigation, but not final colors, typography, or pixel spacing. Check those things, and do not fail an implementation for a color or font the wireframe never specified. The app's Material theme under `ui/theme/` governs the visual style.
- **Read-only:** use Figma tools only to read. Never modify the design file.

Screen frames, as a starting point. This is a snapshot taken on 2026-10-14; node IDs change when someone restructures the file, so re-resolve by name with `get_metadata` if an ID fails:

| Flow section | Screen frame | Node ID |
|---|---|---|
| Login | Auth Screen (Google sign-in) | `28:172` |
| Dashboard | Dashboard - no active study session | `25:5` |
| Dashboard | Dashboard - active study session | `28:92` |
| Dashboard | Add new screen (task/session form) | `57:1328` |
| Calendar | Calendar week view | `30:832` |
| Group session | Group sessions (list) | `61:1611` |
| Group session | Group sessions - expanded view | `68:2057` |
| Group session | Add new group session screen | `68:1954` |
| Group session | Add new group session screen (visibility menu) | `68:2001` |
| Account | Settings screen | `432:1542` |
| Session feedback | Feedback screen | `66:67` |
| Session proposal | Calendar week view (proposed session) | `66:293` |

## Getting the design

1. Find the frame for the screen being changed. Use the table above, or the Figma URL from the issue or the user. If the PR touches a screen that isn't in the table, call `get_metadata` on the **section** node for that flow (not the whole page: the full page is large and wastes context) and look the frame up by name.
2. Read structure with `get_metadata` on the frame: layer names, hierarchy, sizes, and which layers are hidden.
3. Look at it with `get_screenshot` on the frame, when you can fetch the image URL it returns.
4. Use `get_design_context` only when you need extracted specifics beyond structure, and load the `figma:figma-design-to-code` skill first, since the tool requires that guidance. Treat any reference code it returns as a hint to adapt to this project's Compose components and theme, never as code to paste.

If the Figma connector is unavailable or returns an error, say so plainly. Do not claim the UI matches, and leave the PR's "UI matches Figma" box unticked.

## What to check

Compare the implementation (the composables and ViewModel state, by reading the code) with the frame:

- **Elements and order:** every visible layer has a counterpart, in the same top-to-bottom, left-to-right order. Layer names often hint at the element (`MainMenu`, `FloatingAddButton`, `Search button`, `Filter button`, `Sessions scroll view`, `TaskContainer`).
- **States:** the design often draws several states of one screen (empty vs active session, collapsed vs expanded list item, a picker modal open). Each drawn state needs an implementation and, ideally, a UI test.
- **Content and labels:** visible text such as titles, section headings and button labels.
- **Navigation:** the `Interaction Click` / `OnClick` annotation frames mark where taps lead. Confirm each tap goes where the annotation points.
- **Hidden layers:** layers marked `hidden="true"` are not part of the design (for example the `SearchBar` hidden on the dashboard). Do not implement them, and do not flag them as missing.
- **Canvas notes are requirements.** Plain text placed on the canvas can state a rule. The group-session flow, for instance, notes that group sessions are only study sessions, not courses or exercises. Check the implementation respects it.
- **Shared components stay shared:** the bottom `MainMenu` (Dashboard, Calendar, Group session) is already `BottomNavigationMenu`. A new screen should reuse it, not rebuild it.

## Reporting

Report the result as a short table, with file and line number for every code reference (the repo requires line numbers when referring to code):

| Design element | In code? | Evidence | Gap or note |
|---|---|---|---|
| Bottom menu, 3 tabs | Yes | `GroupSessionScreen.kt:41-47` | Matches |
| Floating add button | No | n/a | Missing |

Then say plainly what you could not verify. The pixel-level rendering needs an emulator or a screenshot from the user, so for UI changes ask the user for screenshots or a recording for the PR (the template requires them) rather than assuming the render looks right.

**Deviations:** when the implementation intentionally differs from the design, never diverge silently. List each deviation and the reason under "Notes for the reviewer" in the PR, and let the user decide whether to change the code or ask the designer to update Figma.

# Needs a MCP connection to Figma 

## Worked example

Group sessions list (`61:1611`) against `ui/groupsession/GroupSessionScreen.kt` as it stands:

| Design element | In code? | Evidence | Gap or note |
|---|---|---|---|
| Header title "Group sessions" | Yes | `GroupSessionScreen.kt:34` | Matches; the code also adds a `ProfileButton` (line 37) that this frame doesn't draw |
| Bottom menu, 3 tabs, Group session selected | Yes | `GroupSessionScreen.kt:41-47`, `BottomNavigationMenu.kt:28-32` | Matches |
| Search field and filter button | No | n/a | Missing |
| Sessions scroll view (owner avatar + "owner - subject" rows) | No | `GroupSessionScreen.kt:48` is a placeholder `Text` | Missing |
| Expanded row (members, location) | No | n/a | Missing state |
| Floating add button | No | n/a | Missing |
| Add group session screens (with visibility menu: Everyone, Friends only, Custom selection) | No | n/a | Missing screens |

The screen is still a stub, so the check correctly reports that the UI does not yet match, and the PR checkbox stays unticked until the list is built.
