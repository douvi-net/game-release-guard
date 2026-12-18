# Working with Game Release Guard

This repository is a workflow kit, not a game or deployment service. Never add live credentials, player data, proprietary assets or deploy hooks to it. Validate changes with `python3 -m unittest discover -s tests -v`.

If adapting this guidance into a game project, preserve the project's existing rules. Trigger `$game-release-guard` for gameplay, monetization, player data, roadmap, QA and release tasks. Work in isolated branches, identify the live baseline before editing, and treat approval as bound to the exact artifact and destination. A test pass is not approval to publish. Do not change live systems unless the current user specifically authorizes that target and artifact.
