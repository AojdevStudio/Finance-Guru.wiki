# Development

Repository documentation is the source reference for contributors and local
operations. This Wiki provides the reader-facing path; avoid duplicating
implementation detail when a source document is more appropriate.

## Local checks

```bash
uv run pytest -m "not integration"
uv run ruff check .
uv run ruff format --check .
uv run mypy src/
bun run docs:check-links
```

The focused test command verifies local code behavior. It is not evidence of a
production deployment, release, account connection, or market-data result.

## Documentation changes

- Keep reader journeys in this Wiki.
- Keep contributor, operational, and source-reference material in `docs/`.
- Update the [evidence ledger](https://github.com/AojdevStudio/Finance-Guru/blob/main/docs/reference/wiki-evidence-ledger.md) whenever a published
  claim changes.
- Select a Wiki-impact status in the repository pull-request template.

For current contributor rules, read the repository’s
[contributing guide](https://github.com/AojdevStudio/Finance-Guru/blob/main/docs/CONTRIBUTING.md).
For publication steps, read [[Wiki Maintenance]].
