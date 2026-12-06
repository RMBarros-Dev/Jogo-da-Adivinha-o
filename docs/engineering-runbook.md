# Integration, rollback and release runbook

Draft only. Before activation verify check-run app IDs (15368 is a candidate), CodeQL alerts and feature availability, tags, squash settings and API acceptance. CodeQL blocks high/critical security alerts and error-level quality alerts; do not activate if analysis coverage is unavailable.

Metrics: install a dedicated GitHub App on selected repositories only, with Contents and Pull requests write and Metadata read. Set METRICS_APP_ID variable and METRICS_APP_PRIVATE_KEY secret separately after approval. Installation token is minted only for changed metrics, scoped to current repository; no bypass. Review generated PR manually. No real authentication test until configured.

Integration: record base and head SHA, review diff and alerts, require all checks on current head, obtain authorization, squash merge, record resulting SHA. After the merge to `master`, verify Jogo da Adivinhacao CI, CodeQL (C#), and the smoke test below; this console app has no deployment endpoint. Stop rollout on failure. Revert squash commit via reviewed PR; never force push. This game has no database migration or persistent state to restore.

Release: list tags, check manifest and public contract, select SemVer, update Unreleased, verify final SHA and checks, obtain publication approval. Never overwrite a tag; revert or issue a new patch.

Required contexts:
- Restore and build .NET application
- Analyze csharp
- Dependency security audit
- Metrics runtime and publishing validation

## Smoke test
Run dotnet test; verify guesses at boundaries, invalid input, replay and EOF. For rollback revert the squash commit through a reviewed PR and rerun tests.

## Metrics publication and recovery
The weekly workflow builds the language table and SVG for the game. Equal byte counts are ordered by language name. Publication uses a branch derived from the `master` checkout SHA and generated Git tree, not the workflow attempt number. If branch creation succeeds but PR creation fails, check for an existing PR for that exact branch and rerun on the same base and generated data to reuse it. Do not force-push or delete the ref on an ambiguous API response. If the base or generated data changed, inspect the old ref before any cleanup; it is not proof of an open PR. Run `python -m unittest discover -s tests -p 'test_metrics_publish.py' -v` to exercise branch preservation and retry against a local bare remote without credentials.
