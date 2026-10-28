We use [uv](https://docs.astral.sh/uv/) to manage `mepo` development.

## Install uv

```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Check out mepo

```shell
git clone git@github.com:GEOS-ESM/mepo.git
cd mepo
```

## Manage via uv

### Choose Python and create the environment

`mepo` requires Python 3.9 or newer. To develop against the minimum supported version:

```shell
uv python pin 3.9
uv sync
```

The pin writes `.python-version`. `uv sync` creates `.venv`, installs development
dependencies, and installs the checkout's `mepo` executable in `.venv/bin`.
Exact package versions and installation output depend on the checkout's lockfile.

`uv` can download Python or [use an existing installation](https://docs.astral.sh/uv/guides/install-python/#using-existing-python-versions).

Use `uv run mepo --help` without activating the environment, or activate it:

```shell
source .venv/bin/activate
```

### Run tests

```shell
uv run pytest -v
```

The full suite clones repositories from GitHub and needs network access.

### Update command documentation

```shell
uv run python docs/make_md_docs.py
```

Review the generated `Mepo-Commands.md` and copy it into the separate wiki
checkout. It documents the current development source, including unreleased
changes; it is not automatically published to the wiki.

### Build and publish

After updating the version and preparing the release, build with:

```shell
uv build
```

This creates `dist/mepo-<version>-py3-none-any.whl` and
`dist/mepo-<version>.tar.gz`. Follow the [release checklist](Releasing-Mepo)
before publishing, and publish only the intended release's artifacts.
