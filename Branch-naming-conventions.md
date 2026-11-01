$\color{green}{\text{feat}}$ — New feature or functionality

$\color{green}{\text{fix}}$ — Bug fix

$\color{green}{\text{docs}}$ — Documentation changes

$\color{green}{\text{style}}$ — Formatting/style changes; no behavior change

$\color{green}{\text{refactor}}$ — Restructure code without changing behavior

$\color{green}{\text{test}}$ — Add, update, or fix tests

$\color{green}{\text{chore}}$ — Maintenance, dependencies, miscellaneous tasks

$\color{green}{\text{build}}$ — Build system/configuration changes

$\color{green}{\text{ci}}$ — CI/CD configuration or pipeline changes

$\color{green}{\text{perf}}$ — Performance improvements

$\color{green}{\text{revert}}$ — Revert a previous change

These work for commit message as well as branch naming.

For commit messages, write the prefix first, then a short subject that **starts with a capital letter** and is in the imperative, for example “refactor: Share validation across activities” (the whole subject line is at most 50 characters). An optional scope is fine, for example “feat(calendar): Add event pickers”.

For branches, use the shortened prefix, not the full word: `feat/feature-name`, from main branch of course. Keep the name short and in kebab-case.

Also see: https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md#writing-good-commit-messages
