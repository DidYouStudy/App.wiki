# Welcome to the App wiki!

As suggested by the project warmup, we will keep track of all important decisions here to have a common place to refer to, ensuring everyone knows how to handle defined procedures and avoid confusion.
We will also capture things like code review processes, communication protocols, naming conventions, etc.

## Code review process
### Checklist:
- Good functionality, checked against the provided user story
- Appropriate design choices, e.g. appropriate structure of the code or consistency with the codebase
- Sensible and working tests
- Appropriate and descriptive naming of functions and variables
- Clear comments about new classes and functions

### A good pull request should be:
- Small, e.g. no more than a few hundred lines, and focused on one issue
- Have a clear title, and a description of the context, i.e. what was implemented, for which reason, and in which ways

## Branch naming conventions
- feat — New feature or functionality
- fix — Bug fix
- docs — Documentation changes
- style — Formatting/style changes; no behavior change
- refactor — Restructure code without changing behavior
- test — Add, update, or fix tests
- chore — Maintenance, dependencies, miscellaneous tasks
- build — Build system/configuration changes
- ci — CI/CD configuration or pipeline changes
- perf — Performance improvements
- revert — Revert a previous change

These work for commit message as well as branch naming, 
For commit messages you can for example write “feat(specify): short description” or for branches, just like : feature/feature-name, from main branch of course
Also see this [guide for writing good commit messages](https://github.com/swent-epfl/public/blob/main/bootcamp/docs/CommitMessages.md#writing-good-commit-messages).

## Communication protocol for handling complex merges or potential conflicts
### Main branch protection rules
Before merging anything in main, at least one reviewer must approve this pull request.

### Never Resolve Shared Logic Alone
If a merge conflict touches business logic written by teammate A, teammate B does not guess teammate A's intent. Both developers sit down (in person or on a call) to resolve it together.

### Dedicated Channel
Any pull request is automatically announced by the GitHub bot in the Discord server, in the `pull-requests` channel.

### Branch Freshness
To prevent "mega-conflicts," everyone  pulls main frequently rather than letting long-lived feature branches drift for two weeks.

## Links:
### Figma
For the design of the app, we have created a Figma project which includes mockups and tracks the design work. You can access it using this [link](https://www.figma.com/design/6Gggv7H9nuavBmqqvplxkD/DidYouStudy-?node-id=0-1&t=iAHZkCCt5bS0c0vp-1).

### Architecture Design
You can access the architecture design of the app in the same Figma project, or using the following [link](https://www.figma.com/design/6Gggv7H9nuavBmqqvplxkD/DidYouStudy-?node-id=127-449&t=cvg3umobGP4bajTg-1).


