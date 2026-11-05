# Adding strings and numbers to the UI

This guide explains how to add **text** (labels, messages, errors) and **numbers** (`dp`, `sp`, colours, shapes, alpha) to a screen, and how to turn a failure into a message the user can read.

It is based on PR [#192 – Move hardcoded UI strings and numbers to resources](https://github.com/DidYouStudy/App/pull/192) (closes [#126](https://github.com/DidYouStudy/App/issues/126)). All code links point to the PR's head commit [`5fc984d`](https://github.com/DidYouStudy/App/tree/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab), so the line numbers stay correct even after the files change.

## TL;DR

- **No text literal in a composable or a ViewModel.** Text goes into `app/src/main/res/values/strings.xml` and is read with `stringResource(...)`.
- **No `dp`, `sp`, colour or shape literal in a screen.** Use `Spacing`, `Dimens`, `MaterialTheme.typography`, `MaterialTheme.colorScheme`, `AlphaTokens`, or a named token in `ui/theme/`.
- **ViewModels never expose text.** They expose a typed error (`PreferencesError`, `SettingsError`, `AuthError`), and the screen turns it into a string with `toMessageRes()`.
- **Never show `exception.message` or `exception.localizedMessage` to the user.**
- **Every new string mapping, token and error comes with a test**, as `AGENTS.md` requires.

## Contents

1. [Why we do this](#1-why-we-do-this)
2. [Adding a string](#2-adding-a-string)
3. [Adding a number](#3-adding-a-number)
4. [Errors: from exception to translated message](#4-errors-from-exception-to-translated-message)
5. [Testing](#5-testing)
6. [Checklist before you open the PR](#6-checklist-before-you-open-the-pr)
7. [Known leftovers](#7-known-leftovers)

---

## 1. Why we do this

| Problem with a literal | What the resource or token fixes |
|---|---|
| `Text("Save")` is English forever. | `strings.xml` can get a `values-fr/strings.xml` later, and every screen follows the device language. |
| `16.dp` copied into 30 places drifts away from Figma. | One `Spacing.large` changes everywhere at once. |
| A ViewModel that holds `"Failed to load preferences"` **keeps it in the old language** after the user changes the device language: the ViewModel survives configuration changes, including a locale change. | The ViewModel holds `PreferencesError.LOAD_FAILED`, and the screen resolves the text on every recomposition, in the current language. |
| `exception.localizedMessage` shows text such as `PERMISSION_DENIED: Missing or insufficient permissions.`: technical, untranslated, and it may leak internal details. | The user sees a short, translated sentence that tells them what to do next. |
| Tests that match on English text or on exception text break when the wording changes. | Tests compare enums in ViewModels, and read the expected text from resources in UI tests. |

It also keeps the MVVM split from `AGENTS.md`: the ViewModel says *what* happened, and the UI decides *how to say it*.

---

## 2. Adding a string

### 2.1 Check whether it already exists

Search `strings.xml` first (in Android Studio, use <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>F</kbd> with the visible text). PR #192 found that `preferences_save_button` and the `settings_error_*` strings already existed but were **unused**, while the screens still hardcoded `"Save"` and the error text.

### 2.2 Name it

Use lower `snake_case`, with the pattern `<screen or feature>_<element>[_<detail>]`. Put it next to the other strings of the same screen: [`strings.xml`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml) is grouped by screen, with comments such as `<!-- Event Planning -->` (line 74) and `<!-- Group Sessions Screen -->` (line 101).

| Kind | Pattern | Examples (line in `strings.xml`) |
|---|---|---|
| Screen title | `<screen>_title` / `<screen>_header` | `calendar_title` (34), `settings_header` (65) |
| Button | `<screen>_<action>_button` | `preferences_save_button` (61), `settings_logout_button` (72) |
| Error | `<screen>_error_<what>` | `preferences_error_load_failed` (63), `settings_error_failed_to_sign_out` (32) |
| Content description | `<screen>_<element>_description` | `profile_button_description` (33), `calendar_next_week_description` (37) |
| Navigation label | `nav_tab_<tab>` | `nav_tab_group_session` (11) |
| Shared across screens | no prefix | `not_implemented` (8), `confirm` (98), `cancel` (99) |

**When to share a string:** only when it means exactly the same thing everywhere. `not_implemented` is shared by 5 call sites. On the other hand, the two "Save" buttons have separate entries (`preferences_save_button`, line 61, and `event_planning_save_button`, line 76): a translator may need a different word in each context, and one screen can change its label without touching the other.

### 2.3 Use it in a composable

```kotlin
// Before
text = "Save",
// After: PreferencesScreen.kt:297
text = stringResource(id = R.string.preferences_save_button),
```

See [`PreferencesScreen.kt:297`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesScreen.kt#L297).

Content descriptions are user-facing text too (screen readers read them aloud), so they also come from resources. A purely decorative icon uses `contentDescription = null`.

> **Tip:** in Android Studio, put the cursor on a string literal, press <kbd>Alt</kbd>+<kbd>Enter</kbd> and choose **Extract string resource**.

### 2.4 Text with variables: use format arguments, never concatenation

Before PR #192, `GroupSessionScreen` built its text in Kotlin:

```kotlin
text = "$dateLabel · $startLabel – $endLabel"
"+$extraCount"
```

After, [`strings.xml:132-135`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml#L132-L135):

```xml
<!-- %1$s: day ("Today" or a weekday), %2$s: start time, %3$s: end time -->
<string name="group_session_date_time_range">%1$s · %2$s – %3$s</string>
<!-- Number of members not shown as an avatar in the participants pill -->
<string name="group_session_extra_members">+%1$d</string>
```

and [`GroupSessionScreen.kt:462-468`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L462-L468) and [`:538`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L538):

```kotlin
text = stringResource(R.string.group_session_date_time_range, dateLabel, startLabel, endLabel)
stringResource(R.string.group_session_extra_members, extraCount)
```

Rules:

- **Use positional placeholders** (`%1$s`, `%2$s`, …), so a translator can change the order of the values.
- Use `%1$s` for text and `%1$d` for whole numbers.
- **Add an XML comment** above any string that has placeholders, saying what each one holds. The translator only sees the XML, not your Kotlin.
- **Symbols and separators belong to the string.** `·`, `–` and `+` are part of the sentence: another language may use different punctuation or a different order, and right-to-left languages reverse it.

### 2.5 Counts: use `<plurals>`

[`strings.xml:45-52`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml#L45-L52):

```xml
<plurals name="preferences_import_schedule_success">
    <item quantity="one">Imported %d event</item>
    <item quantity="other">Imported %d events</item>
</plurals>
```

Read it with `pluralStringResource` in a composable, or with `resources.getQuantityString` outside one ([`ScheduleImportLauncher.kt:44-48`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/ScheduleImportLauncher.kt#L44-L48)):

```kotlin
// In a composable
pluralStringResource(R.plurals.preferences_import_schedule_success, count, count)
// Outside composition
resources.getQuantityString(R.plurals.preferences_import_schedule_success, s.count, s.count)
```

`count` is passed **twice**: the first one picks the plural form, and the second one fills `%d`.

**Do not** write two strings (`_one` / `_other`) and choose with `if (n == 1)`. That works in English, but French uses the singular for 0 too, and Polish, Russian or Arabic have three to six forms. [`GroupSessionScreen.kt:661-670`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L661-L670) still does this, with [`strings.xml:124-127`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml#L124-L127). If you work on that code, move it to `<plurals>`.

### 2.6 Text needed outside composition

`stringResource` is `@Composable`, so you cannot call it inside `LaunchedEffect`, a click callback or a `Toast`. You have two options:

1. **Resolve the text during composition and pass it in.** See [`SettingsScreen.kt:63-72`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsScreen.kt#L63-L72), explained in [section 4.6](#46-step-6-show-it-in-the-screen).
2. **Capture `Resources` during composition, then read from it later.** See [`ScheduleImportLauncher.kt:27`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/ScheduleImportLauncher.kt#L27) (`val resources = LocalResources.current`), used inside the `LaunchedEffect` at lines 36-64.

### 2.7 Types that carry a label hold a `@StringRes Int`, not a `String`

The bottom bar's `Tab` used to hold `val name: String` and showed `"GroupSession"`, which was a code identifier displayed as a label. Now it holds a resource id ([`BottomNavigationMenu.kt:31-38`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/navigation/BottomNavigationMenu.kt#L31-L38)):

```kotlin
sealed class Tab(@StringRes val labelRes: Int, val icon: ImageVector, val destination: Screen) {
  object Dashboard : Tab(R.string.nav_tab_dashboard, Icons.Outlined.Timeline, Screen.Dashboard)
  // ...
}
```

and resolves it only when it draws the tab ([line 63](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/navigation/BottomNavigationMenu.kt#L63)): `text = stringResource(tab.labelRes)`. The `@StringRes` annotation lets lint catch you passing an unrelated `Int`.

### 2.8 Fallback text is chosen by the UI, not the ViewModel

`SettingsViewModel` used to fall back to `DEFAULT_USERNAME = "User"`, a hardcoded English constant. Now:

- the state uses `null` for "unknown" ([`SettingsViewModel.kt:31-36`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsViewModel.kt#L31-L36) and lines 65-68);
- the screen picks the translated fallback ([`SettingsScreen.kt:77`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsScreen.kt#L77)):

```kotlin
username = uiState.username ?: stringResource(R.string.default_username),
```

As a side effect, this also fixed the `"Hello, !"` greeting shown after sign-out, which now reads `"Hello, User!"`.

### 2.9 Special characters in `strings.xml`

| You want | Write |
|---|---|
| `'` (apostrophe) | `\'` |
| `"` | `\"` |
| `&` / `<` | `&amp;` / `&lt;` |
| `…` (ellipsis) | `&#8230;` or `…`, not `...` (see `event_planning_add_title`, line 75) |
| A literal `%` in a formatted string | `%%` |
| `—`, `·`, `–` | Type them directly; the file is UTF-8 (see `dashboard_stat_empty_value`, line 28) |

### 2.10 What does *not* go into `strings.xml`

- **Test tags.** They are never shown and must not change with the language. They stay `const val`s in an `object XxxTestTags`, as in [`SignInScreen.kt:46`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L46).
- **Identifiers:** Firestore collection and field names, navigation routes, log tags, intent extras.
- **User or server data**, such as subject names and usernames. It is shown as it is. Only the text *around* it (`Hello, %1$s!`) is a resource.

### 2.11 Adding a translation later

Create `app/src/main/res/values-<lang>/strings.xml` (for example `values-fr`) with the **same names**. Any missing name falls back to `values/strings.xml`, and lint's `MissingTranslation` check lists the gaps. In Android Studio, right-click `strings.xml` and choose **Open Translations Editor** to see every language side by side.

---

## 3. Adding a number

### 3.1 Where each kind of number goes

| You need | Use | Defined in |
|---|---|---|
| Padding, gap, spacer | `Spacing.*` | [`Dimens.kt:9-19`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L9-L19) |
| Size, height, width, border, corner radius, offset | `Dimens.*` | [`Dimens.kt:22-104`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L22-L104) |
| Font size, line height, weight | `MaterialTheme.typography.*`, otherwise a style in `Type.kt` | [`Type.kt`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Type.kt) |
| Colour | `MaterialTheme.colorScheme.*`, otherwise a named colour in `Color.kt` | [`Color.kt`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Color.kt) |
| Transparency | `AlphaTokens.*` | [`AlphaTokens.kt:4-8`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/AlphaTokens.kt#L4-L8) |
| Pill or fully round shape | `CircleShape` | Compose |
| Rounded rectangle | `RoundedCornerShape(Dimens.cornerMedium)` | [`Dimens.kt:24-28`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L24-L28) |

### 3.2 `Spacing`: a fixed scale

`Spacing` is a scale: 2, 4, 8, 10, 12, 14, 16, 20, 24 dp, from `extraExtraSmall` to `extraExtraLarge`. Pick a step:

```kotlin
// Before
.padding(horizontal = 16.dp, vertical = 8.dp)
verticalArrangement = Arrangement.spacedBy(8.dp)
// After: PreferencesScreen.kt
.padding(horizontal = Spacing.large, vertical = Spacing.small)
verticalArrangement = Arrangement.spacedBy(Spacing.small)
```

If Figma asks for a value that is not on the scale, first check whether the nearest step works. Add a new step only when the exact value matters. PR #192 added `extraExtraLarge = 24.dp` ([`Dimens.kt:18`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L18)) for the bottom spacer of Settings.

### 3.3 `Dimens`: name it by what it *is*, not by its value

- **Reuse a general token** when the meaning matches: `iconSizeSmall`, `iconSizeMedium`, `borderThin`, `cornerMedium`, `progressIndicatorStrokeWidth`.
- **Add a screen-prefixed token** for a one-off Figma measurement, under a `// <Screen> screen` comment. See the Settings group ([`Dimens.kt:54-62`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L54-L62)) and the Preferences group (lines 64-66).
- **A KDoc explains a value that comes from somewhere specific** ([`Dimens.kt:48-49`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L48-L49)):

  ```kotlin
  /** Matches the "Generic avatar" of the Figma app bar. */
  val profileButtonSize = 49.dp
  ```

> ⚠️ **The same value does not mean the same token.** `avatarSizeSmall`, `googleLogoSize` and `iconSizeMedium` are all `20.dp` ([`Dimens.kt:31`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L31), [`:46`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L46), [`:52`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Dimens.kt#L52)). The logout icon uses `iconSizeMedium`, not `googleLogoSize`: if the Google logo changes size one day, the logout icon must not change with it. Never name a token after its value (`twentyDp`).

If you move an existing constant into `Dimens`, update every caller, tests included. For example, `ProfileButtonSize`, a top-level `val` in `ProfileButton.kt`, became `Dimens.profileButtonSize`, and `ProfileButtonTest` now asserts `assertWidthIsEqualTo(Dimens.profileButtonSize)`.

### 3.4 Text styles

Start from a Material 3 style. PR #192 used this mapping:

| Old literal | Material 3 style (size / line height) | Example |
|---|---|---|
| `36.sp` title | `displaySmall` (36 / 44) | [`SignInScreen.kt:93`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L93) |
| `22.sp` value | `titleLarge` (22 / 28) | Dashboard stat value |
| `16.sp` row title | `titleMedium` (16 / 24) | Dashboard session subject |
| `14.sp` body text | `bodyMedium` (14 / 20) | Dashboard empty and hint text |
| `14.sp` label | `labelLarge` (14 / 20) | Dashboard stat label |
| `18.sp` card heading | *(none in M3)* → `Typography.cardTitle` | [`DashboardContent.kt:107`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/dashboard/DashboardContent.kt#L107) |

You can keep a `fontWeight =` override next to `style =` when Figma asks for another weight. `DashboardContent` keeps `FontWeight.SemiBold` on its card titles, for example.

**No Material style fits?** Add an extension property to `Typography`, derived from the closest style ([`Type.kt:39-44`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Type.kt#L39-L44)):

```kotlin
/**
 * Heading of a dashboard card. Material 3 has no 18sp style (titleMedium is 16sp, titleLarge is
 * 22sp), so this derives one from titleLarge with a matching line height.
 */
val Typography.cardTitle: TextStyle
  get() = titleLarge.copy(fontSize = 18.sp, lineHeight = 24.sp)
```

- Use it as `MaterialTheme.typography.cardTitle`.
- Using `copy()` keeps the font family, weight and letter spacing tied to the theme. `TypeTest` checks this.
- **Always set `lineHeight` together with `fontSize`.** Otherwise the style keeps `titleLarge`'s 28sp line height under an 18sp font.

**A style fixed by a brand, which must not follow the theme**, is a plain `val`, with a comment explaining why ([`Type.kt:46-51`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Type.kt#L46-L51), used at [`SignInScreen.kt:135`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L135)):

```kotlin
val GoogleButtonTextStyle =
    TextStyle(fontSize = 14.sp, fontWeight = FontWeight.Medium, letterSpacing = 0.25.sp)
```

> ⚠️ **Replacing `fontSize = X.sp` with `style = …` also changes the line height.** A `Text` with only `fontSize` keeps the default `bodyLarge` line height (24sp), while a Material style brings its own. In PR #192 this made the sign-in title box about 20dp taller (44 − 24) and the Dashboard 14sp rows tighter (20 instead of 24). **Attach before and after screenshots** to the PR whenever you make this change.

### 3.5 Colours

1. **Use a theme role first:** `MaterialTheme.colorScheme.primary`, `onSurface`, `onSurfaceVariant`, `error`, `secondaryContainer`, … These follow light and dark mode automatically.
2. **A colour that must not follow the theme** (brand guidelines, data categories) gets a named `val` in `Color.kt`, with a comment saying why it is not a theme role ([`Color.kt:19-22`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Color.kt#L19-L22)). PR #192 replaced `Color.White` with `GoogleButtonBackground` ([`SignInScreen.kt:107`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L107)).
3. **A colour that needs a dark variant** is defined as a pair and chosen by a function, as the event-type colours do ([`Color.kt:24-66`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/theme/Color.kt#L24-L66)).
4. **For transparency**, write `MaterialTheme.colorScheme.primary.copy(alpha = AlphaTokens.DISABLED)`, not `alpha = 0.6f`.

### 3.6 Shapes

`RoundedCornerShape(50)` means "50 % of the height", so it is a pill. That is exactly `CircleShape`, which says so more clearly ([`SignInScreen.kt:106`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L106)). For any other radius, use `RoundedCornerShape(Dimens.cornerX)`.

### 3.7 What is *not* a UI number

- Layout ratios: `Modifier.weight(1f)`.
- Percentages: `CornerSize(50)` in [`PreferencesScreenHelper.kt:154`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesScreenHelper.kt#L154) stays as it is. The line below it, which used `CornerSize(4.dp)`, became `CornerSize(Dimens.cornerExtraSmall)`.
- Logic constants such as timeouts, limits or page sizes. Give them a named `const val` next to the code that uses them, not in `Dimens`.

---

## 4. Errors: from exception to translated message

### 4.1 The rule

> The **ViewModel** exposes *what* went wrong, as an enum value. The **screen** decides *how to say it*, with a string resource. Raw exception text never reaches the user.

```mermaid
flowchart LR
    R["Repository<br/>Result.failure / throws"] -->|exception| VM["ViewModel<br/>catch → XError enum<br/>stored in UI state"]
    VM -->|"XError (no text)"| S["Screen<br/>error.toMessageRes()<br/>→ stringResource()"]
    S --> U["Snackbar / Text / Toast<br/>in the device language"]
    R -.->|"exception kept as cause,<br/>for logs only"| L[(Logs)]
```

**Before** (`PreferencesViewModel`, from the PR diff):

```kotlin
.onFailure { exception ->
  _uiState.value =
      PreferencesUiState.Error(exception.localizedMessage ?: "Failed to load preferences")
}
```

This has four problems: the fallback is English only, the Firestore message is technical, the text is frozen in the language active when the error happened, and tests have to match the exception text.

**After** ([`PreferencesViewModel.kt:66`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesViewModel.kt#L66)):

```kotlin
.onFailure { _uiState.value = PreferencesUiState.Error(PreferencesError.LOAD_FAILED) }
```

### 4.2 Step 1: define the error enum

Create `ui/<feature>/<Feature>Error.kt`, with a KDoc on the class and on every value ([`PreferencesError.kt:7-22`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesError.kt#L7-L22)):

```kotlin
/**
 * Failures the preferences screen can report.
 *
 * The ViewModel exposes these values instead of text, so it stays free of Android resources and the
 * UI resolves the message in the current language with [toMessageRes].
 */
enum class PreferencesError {
  /** No user is signed in, so there are no preferences to load or save. */
  NO_SIGNED_IN_USER,

  /** Reading the user's preferences failed. */
  LOAD_FAILED,

  /** Writing the user's preferences failed. */
  SAVE_FAILED,
}
```

- **Name each value after what failed for the user** (`LOAD_FAILED`, `SIGN_OUT_FAILED`), not after the exception class (`FIRESTORE_EXCEPTION`).
- **One value per message the user needs to tell apart.** Use separate values when the user would react differently, for example "check your connection" versus "sign in again". If they would not, one value is enough.
- **Where the enum lives:**
  - in `ui/<feature>/`, when the ViewModel decides which kind of failure it is (`PreferencesError`, `SettingsError`);
  - in `model/`, when the **repository** decides. For example, `AuthError` lives in [`model/auth/AuthException.kt:5-19`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/model/auth/AuthException.kt#L5-L19): the repository turns SDK exceptions into an `AuthException` that carries an `AuthError` and keeps the original exception as `cause`, for logs only. The mapper to text still lives in `ui/` (see the next steps), because only the UI layer knows about `R.string`.

### 4.3 Step 2: add the messages

Add the messages to `strings.xml`, next to the screen's other strings ([`strings.xml:62-64`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml#L62-L64)):

```xml
<string name="preferences_error_no_signed_in_user">No signed-in user.</string>
<string name="preferences_error_load_failed">Failed to load preferences.</string>
<string name="preferences_error_save_failed">Failed to save preferences.</string>
```

Write a full sentence ending with a period. Say what happened and, when possible, what the user can do about it: `"No internet connection. Check your network and try again."` ([`strings.xml:15`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/res/values/strings.xml#L15)).

### 4.4 Step 3: map each error to a message

Put the mapper in the same file as the enum, or in `ui/` next to the screen when the enum lives in `model/` ([`PreferencesError.kt:24-31`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesError.kt#L24-L31)):

```kotlin
/** Returns the string resource shown to the user for this error. */
@StringRes
fun PreferencesError.toMessageRes(): Int =
    when (this) {
      PreferencesError.NO_SIGNED_IN_USER -> R.string.preferences_error_no_signed_in_user
      PreferencesError.LOAD_FAILED -> R.string.preferences_error_load_failed
      PreferencesError.SAVE_FAILED -> R.string.preferences_error_save_failed
    }
```

- **No `else` branch.** Because the `when` is exhaustive, adding a new enum value without a message is a **compile error**. That is exactly what we want.
- Annotate it with `@StringRes`, so lint checks its callers.
- Always call it `toMessageRes()`, as in [`AuthErrorMessages.kt:8-19`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/AuthErrorMessages.kt#L8-L19) and [`SettingsError.kt:21-27`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsError.kt#L21-L27), so the pattern is easy to recognise.

### 4.5 Steps 4 and 5: expose the error from the ViewModel and catch exceptions

**Step 4: pick the shape of the UI state.** There are two shapes:

| Shape | When to use it | Example |
|---|---|---|
| An error **state** that replaces the content: `data class Error(val error: PreferencesError) : PreferencesUiState` | The screen has nothing to show without the data (a load failed). It shows the message and a Retry button. | [`PreferencesViewModel.kt:25-26`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesViewModel.kt#L25-L26) |
| An error **field**: `val error: SettingsError? = null` plus `fun clearError()` | The screen stays usable, and the error is shown briefly (in a snackbar). | [`SettingsViewModel.kt:35`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsViewModel.kt#L35), `clearError` at [lines 104-107](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsViewModel.kt#L104-L107) |

**Step 5: catch exceptions correctly.**

When the repository returns a `Result`, handle the failure in `onFailure` ([`PreferencesViewModel.kt:66`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesViewModel.kt#L66) and [`:87`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesViewModel.kt#L87)).

When the repository or a flow throws, use `try`/`catch` ([`SettingsViewModel.kt:82-86`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsViewModel.kt#L82-L86)):

```kotlin
} catch (exception: CancellationException) {
  throw exception
} catch (exception: Exception) {
  _uiState.update { it.copy(isLoading = false, error = SettingsError.LOAD_PROFILE_FAILED) }
}
```

- **Always rethrow `CancellationException` first.** It is how coroutines stop when the user leaves the screen. If you swallow it, you show an error for something that is not a failure, and you keep a cancelled coroutine running. In the rare case where an SDK task cancels the operation while your coroutine is still active, `AuthViewModel` uses `currentCoroutineContext().ensureActive()` to tell the two cases apart ([`AuthViewModel.kt:164-172`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/AuthViewModel.kt#L164-L172)).
- **Reset the busy flags on every path.** Clear `isLoading` in the error branch, as above, or the spinner keeps turning forever. Use `finally` when there are several exits ([`PreferencesViewModel.kt:88-91`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesViewModel.kt#L88-L91)): there, Save is re-enabled even if the save was cancelled or threw.
- **Keep the exception text out of the UI state.** If you need it to debug, log it, or keep it as the `cause` of a model-layer exception as `AuthException` does.

**Silent errors.** Some failures should not be shown at all. For example, the user closing Google's account picker raises `AuthError.CANCELLED`. Filter these out in the ViewModel ([`AuthViewModel.kt:59`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/AuthViewModel.kt#L59) and [`:175`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/AuthViewModel.kt#L175)):

```kotlin
private val silentErrors = setOf(AuthError.CANCELLED, AuthError.CREDENTIAL_STATE_CLEAR_FAILED)
// ...
if (error !in silentErrors) mutableAuthUiState.update { it.copy(error = error) }
```

Because the `when` in the mapper is exhaustive, it still needs a branch for these values. Add a comment explaining why that branch is never reached ([`AuthErrorMessages.kt:16-18`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/AuthErrorMessages.kt#L16-L18)).

### 4.6 Step 6: show it in the screen

Resolve the text **during composition**, using one of these patterns:

**a) Full-screen error state** ([`PreferencesScreen.kt:125`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/PreferencesScreen.kt#L125)):

```kotlin
Text(stringResource(id = state.error.toMessageRes()))
```

**b) Passed to a stateless screen as a `String?`** ([`SignInRoute.kt:32`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInRoute.kt#L32) → [`SignInScreen.kt:60`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/auth/SignInScreen.kt#L60) and lines 156-159):

```kotlin
SignInScreen(
    errorMessage = authUiState.error?.let { stringResource(it.toMessageRes()) },
    // ...
)
```

The stateless composable takes plain text, so previews and tests can call it without a ViewModel.

**c) Snackbar** ([`SettingsScreen.kt:63-72`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/settings/SettingsScreen.kt#L63-L72)):

```kotlin
// Resolve the error text here rather than in the ViewModel, so it follows the device language.
val errorMessage = uiState.error?.let { stringResource(it.toMessageRes()) }

// Show errors from the ViewModel in a snackbar, then clear them.
LaunchedEffect(errorMessage) {
  errorMessage?.let { message ->
    snackbarHostState.showSnackbar(message)
    viewModel.clearError()
  }
}
```

- The text is resolved **before** `LaunchedEffect`, because `stringResource` cannot be called inside the effect's lambda.
- `clearError()` is required. Without it, the snackbar shows again after a rotation. Also, the same error happening twice in a row would not restart the effect, because its key would not change.

**d) Toast for a one-shot result**, consumed afterwards so it is not repeated ([`ScheduleImportLauncher.kt:36-64`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/preferences/ScheduleImportLauncher.kt#L36-L64), with `viewModel.consumeResult()` at line 63).

| Situation | Show it as |
|---|---|
| The screen cannot show anything without the data | Full-screen message and Retry button (a) |
| An action failed and the screen is still usable | Snackbar (c) |
| The error belongs next to a specific control | Inline `Text` (b) |
| The outcome of a system action, such as the file picker | Toast (d) |

### 4.7 Checklist for a new error

- [ ] An `enum` value with a KDoc
- [ ] A `strings.xml` entry named `<screen>_error_<what>`, written as a full sentence
- [ ] A branch in `toMessageRes()`, with no `else`
- [ ] The ViewModel sets the enum, rethrows `CancellationException` and resets its busy flags
- [ ] The screen resolves the text with `stringResource` and clears transient errors
- [ ] Tests, as described in section 5

---

## 5. Testing

`AGENTS.md`: *all new code comes with unit tests.* Here is what to test for each part of the pattern.

### 5.1 The mapper

The safest form iterates over **all** enum entries, so a new value without an expected message makes the test fail ([`AuthErrorMessagesTest.kt:10-26`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/auth/AuthErrorMessagesTest.kt#L10-L26)):

```kotlin
@Test
fun mapsEveryAuthErrorToItsExpectedMessage() {
  val expected = mapOf(AuthError.NETWORK to R.string.sign_in_error_network, /* ... */)

  // getValue throws for a missing key, so forgetting a new entry fails the test.
  AuthError.entries.forEach { error -> assertEquals(expected.getValue(error), error.toMessageRes()) }
}
```

When every error must look different to the user, also check that no two errors share a message ([`PreferencesErrorTest.kt:29-34`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/preferences/PreferencesErrorTest.kt#L29-L34)):

```kotlin
@Test
fun errorsHaveDistinctMessages() {
  val messages = PreferencesError.entries.map { it.toMessageRes() }

  assertEquals(messages.size, messages.toSet().size)
}
```

Skip that second test when errors share a message on purpose: `AuthError.CANCELLED` and `UNKNOWN`, for example.

### 5.2 The ViewModel: assert the enum, not text

[`PreferencesViewModelTest.kt:150-152`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/preferences/PreferencesViewModelTest.kt#L150-L152):

```kotlin
assertEquals(PreferencesUiState.Error(PreferencesError.SAVE_FAILED), viewModel.uiState.value)
// Save is re-enabled so the user can try again.
assertFalse(viewModel.isSaving.value)
```

Also cover an exception with a `null` message (`RuntimeException(null as String?)`). With the enum it gives the same result, and the test proves it ([`PreferencesViewModelTest.kt:103`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/preferences/PreferencesViewModelTest.kt#L103)).

### 5.3 The screen: read the expected text from resources, and check that the raw text is absent

[`PreferencesScreenEditModeTest.kt:121-139`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/preferences/PreferencesScreenEditModeTest.kt#L121-L139):

```kotlin
private val context = ApplicationProvider.getApplicationContext<Context>()

@Test
fun loadFailureShowsTranslatedMessageNotExceptionText() = runTest {
  `when`(repository.getPreferences(userId)).thenReturn(Result.failure(RuntimeException("boom")))
  // ... set content ...
  composeTestRule
      .onNodeWithText(context.getString(R.string.preferences_error_load_failed))
      .assertIsDisplayed()
  composeTestRule.onNodeWithText("boom").assertDoesNotExist()
}
```

- **Never hardcode English in a test.** Instrumented tests run in the device's language, so once a translation exists, `onNodeWithText("Failed to load preferences.")` fails on a French emulator.
- Pass format arguments the same way the screen does: `context.getString(R.string.settings_greeting, context.getString(R.string.default_username))` ([`SettingsScreenTest.kt:381-384`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/settings/SettingsScreenTest.kt#L381-L384)).
- Instrumented tests (`androidTest/`) follow the same pattern, with a small helper ([`PreferencesScreenTests.kt:177-179`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/androidTest/java/com/android/sample/ui/preferences/PreferencesScreenTests.kt#L177-L179)).
- Find nodes **by test tag**, then assert their text from resources. For example, [`BottomNavigationMenuTest`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/navigation/BottomNavigationMenuTest.kt) checks each tab's label, and [`PreferencesScreenEditModeTest.kt:104-116`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/preferences/PreferencesScreenEditModeTest.kt#L104-L116) checks the Save label.

### 5.4 Tokens

- Test derived text styles, such as `cardTitle`, and brand styles: [`TypeTest.kt`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/test/java/com/android/sample/ui/theme/TypeTest.kt) checks the size, the line height, and that the other attributes still follow `titleLarge`.
- When a test checks a size, compare it with the token, not with a literal: `assertWidthIsEqualTo(Dimens.profileButtonSize)`.

### 5.5 When you change existing behaviour

If a test checked the old text (`assertEquals("Network error", state.message)`), **update it to the new behaviour**: assert the enum, or the translated text plus `assertDoesNotExist()` on the raw text. Do not loosen it to `assertTrue(state is Error)`. PR #192 renamed tests such as `..._usesFallback` to `..._setsLoadFailedError`, so their names describe what they now check.

---

## 6. Checklist before you open the PR

- [ ] No user-facing text literal in a composable or a ViewModel
- [ ] No `.dp` / `.sp` / `Color(0x…)` / `RoundedCornerShape(50)` in a screen (they are allowed only in `ui/theme/`)
- [ ] I checked `strings.xml` and `Dimens.kt` for an existing entry before adding one
- [ ] Strings with placeholders use positional arguments and have an XML comment
- [ ] Counts use `<plurals>`
- [ ] Errors use an enum + `toMessageRes()` + strings; no `localizedMessage` in UI state; `CancellationException` is rethrown
- [ ] Tests: the mapper, the ViewModel (enum), and the screen (`getString(...)` + raw text `assertDoesNotExist()`)
- [ ] Before and after screenshots if a text style changed
- [ ] `./gradlew ktfmtCheck check` passes, and `./gradlew connectedDebugAndroidTest` too if `androidTest/` changed
- [ ] `Co-authored-by` lines at the top of the files

Quick searches to find leftovers (run them from the repository root):

```bash
git grep -nE '[0-9]\.(dp|sp)\b' -- 'app/src/main/java/*/ui/*' ':!app/src/main/java/*/ui/theme/*'
```

```bash
git grep -nE 'Text\("|text = "' -- 'app/src/main/java/*/ui/*'
```

```bash
git grep -n 'localizedMessage\|exception.message' -- 'app/src/main/java/*/ui/*'
```

---

## 7. Known leftovers

PR #192 left some files out **on purpose**, to avoid merge conflicts with open branches: event planning (`feat/add-new-screen-part2`) and the calendar screens (`feat/calendar_screen/viewmodel`). At commit `5fc984d`, the searches above still find:

| Where | What | Fix |
|---|---|---|
| `GroupSessionScreen.kt` lines [345](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L345), [511](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L511), [525](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L525), [539](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L539) | `0.dp` elevation; `fontSize = 10.sp` (×2) and `9.sp` | A named elevation token (not `Dimens.noPadding`, see section 3.3); text style tokens (section 3.4) |
| [`GroupSessionScreen.kt:661-670`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/groupsession/GroupSessionScreen.kt#L661-L670) | `_one` / `_other` strings chosen with `if` | `<plurals>` (section 2.5) |
| [`AppViewModel.kt:121`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/app/AppViewModel.kt#L121) | `exception.localizedMessage ?: "Failed to load preferences"` | Error enum (section 4) |
| [`EventPlanningViewModel.kt:135`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/eventplanning/EventPlanningViewModel.kt#L135) | `exception.localizedMessage ?: FAILED_TO_OBSERVE_USER_ERROR` | Error enum (section 4) |
| [`FormContentHelper.kt:496`](https://github.com/DidYouStudy/App/blob/5fc984d10702f9b3bc8327c2e5a427a0b92c4bab/app/src/main/java/com/android/sample/ui/sharedComponents/FormContentHelper.kt#L496) | `"+ Use \"${searchQuery.trim()}\""` | String with `%1$s` (section 2.4) |

If you touch one of these files, fix its leftovers in the same PR, or open a small follow-up PR.

---

## Related

- PR [#192](https://github.com/DidYouStudy/App/pull/192) and issue [#126](https://github.com/DidYouStudy/App/issues/126)
- [`AGENTS.md`](https://github.com/DidYouStudy/App/blob/main/AGENTS.md): MVVM rules and the Definition of done
- [Code review process](Code-review-process)
- Android docs: [String resources](https://developer.android.com/guide/topics/resources/string-resource) (formatting, plurals, escaping) and [Localize your app](https://developer.android.com/guide/topics/resources/localization)
