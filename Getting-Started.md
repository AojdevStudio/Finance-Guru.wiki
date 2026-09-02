# Getting Started

The supported local setup path installs the checked-in Python development
environment. It does not require Google Sheets or Google Drive.

## Prerequisites

- Python 3.12 or later
- [uv](https://docs.astral.sh/uv/)
- Git
- Bun only for `apps/simplefin-sync/`

## Install and verify

```bash
git clone https://github.com/YOUR-USERNAME/Finance-Guru.git
cd Finance-Guru
uv sync --dev
uv run pytest -m "not integration"
uv run python src/analysis/risk_metrics_cli.py AAPL --days 252 --benchmark SPY
```

The legacy `./setup.sh` creates private-profile scaffolding and points to an
unfinished onboarding flow. It is not the supported analysis-engine setup path.

## Create a private instance

Private data lives in an instance directory outside the checkout. Create one
with the checked-in initializer, where `<root>` is the instance directory and
`<repo>` is your engine checkout:

```bash
uv run --project "<repo>" python -m src.cli.instance_init "<root>" --repo "<repo>"
```

The initializer is idempotent. It scaffolds the instance layout, a local git
repository, a `.gitignore`, an `.env` template, and a `pyproject.toml` that
depends on the engine. Because the instance is a uv project, engine tools run
from inside it in module form:

```bash
uv run python -m src.integrations.refresh_all --show
```

To move existing private data out of a checkout, follow the repository’s
[instance migration runbook](https://github.com/AojdevStudio/Finance-Guru/blob/main/docs/runbooks/instance-migration.md).

## Optional local configuration

The instance initializer writes an `.env` template into the instance root.
Fill in provider values there only when you use an optional integration. The
engine reads private paths from `FIN_GURU_DATA_ROOT` when set, and otherwise
from the current working directory.

Never commit `.env`, `family_office.db`, account values, access URLs, or tokens.
For variable-level details, see the repository’s
[API key reference](https://github.com/AojdevStudio/Finance-Guru/blob/main/docs/setup/api-keys.md).

Next: [[CLI Reference]] and [[Privacy]].
