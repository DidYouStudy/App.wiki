## Main branch protection rules
Before merging anything in main, at least one reviewer must approve this pull request.

## Never Resolve Shared Logic Alone
If a merge conflict touches business logic written by teammate A, teammate B does not guess teammate A's intent. Both developers sit down (in person or on a call) to resolve it together.

## Dedicated Channel
Any pull request is automatically announced by the GitHub bot in the Discord server, in the `pull-requests` channel.

## Branch Freshness
To prevent "mega-conflicts," everyone  pulls main frequently rather than letting long-lived feature branches drift for two weeks.