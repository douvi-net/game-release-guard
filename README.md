# Game Release Guard

A project-local Codex skill that guides a game from concept to a controlled release. It covers design, production, retention, monetization, QA and live operations. It does not install a model, change quota, need an API key or deploy anything.

## Use it

1. Copy only `.agents/skills/game-release-guard/` into the matching path in **your game repository**. Review and merge applicable constraints from `AGENTS.md`; do not overwrite existing instructions.
2. Open a new Codex session in that game repository and invoke:

   > $game-release-guard Audit what already ships. Propose the next smallest milestone toward [goal], preserve [invariants], then implement and verify it in an isolated branch or worktree. Do not publish.

3. Before a release, copy the checker into your game tooling, or run it directly from this kit against a private evidence manifest. No dependencies beyond Python 3.10+.

```sh
python3 -m unittest discover -s tests -v
python3 scripts/check_release.py examples/preview.json
```

PowerShell: replace `python3` with `py -3`. The example is synthetic, not a release approval. See the [skill](.agents/skills/game-release-guard/SKILL.md) for the playbook and [release contract](.agents/skills/game-release-guard/references/release.md) for the manifest.

## Design choices

- **Plan from evidence:** inventory the live version, branch, mechanics and existing features before deciding what to build. Roadmap items need an outcome, a non-goal, a measurable signal and a test.
- **Small vertical slices:** ship a complete player-facing loop before stacking features. Prefer a reversible change behind a default-off flag for high-risk experiments.
- **Platform boundaries:** Web Preview, TestFlight and Google Play testing are different targets. Choose explicitly and do not assume a successful desktop simulation is a successful phone or store test.
- **Business checks:** qualify retention and monetization by player experience, storefront policy, correctness and unit economics. No real spend, charge or publication is implied by a QA pass.
- **Honest finish:** report verified evidence, unknowns and next decisions. The checker validates a local decision record, not remote build truth or human identity. It cannot grant approval, protect a branch or prevent an independent deploy.
