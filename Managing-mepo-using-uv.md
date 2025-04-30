We use [uv](https://docs.astral.sh/uv/) to manage `mepo`. 
## Install uv
```shell
curl -LsSf https://astral.sh/uv/install.sh | sh
```

## Checkout mepo
```shell
git clone git@github.com:GEOS-ESM/mepo.git
cd mepo
```

## Manage via uv

#### Specify Python version
We can choose a specific Python version for our project
```shell
uv python pin 3.9
```
This writes `3.9` to the file `.python-version` in the current directory that is used to to create the virtualenv at the next step
#### Create virtualenv

```shell
uv sync
```
This would download the targeted Python version, create the virtualenv `.venv`, install dependencies (for development), and install the executable `mepo` in `.venv/bin`
```
Using CPython 3.9.19  <--- Since we are targeting Python 3.9
Creating virtual environment at: .venv
Resolved 32 packages in 1.57s
      Built mdutils==1.6.0
      Built mepo @ file:///home/pchakrab/workspace/code/mepo/develop
Prepared 30 packages in 964ms
Installed 32 packages in 19ms
 + astroid==3.3.9
 + black==25.1.0
 + cfgv==3.4.0
 + click==8.1.8
 + colorama==0.4.6
 + dill==0.4.0
 + distlib==0.3.9
 + exceptiongroup==1.2.2
 + filelock==3.18.0
 + flake8==7.2.0
 + identify==2.6.10
 + iniconfig==2.1.0
 + isort==6.0.1
 + mccabe==0.7.0
 + mdutils==1.6.0
 + mepo==2.4.0 (from file:///home/pchakrab/workspace/code/mepo/develop)
 + mypy-extensions==1.1.0
 + nodeenv==1.9.1
 + packaging==25.0
 + pathspec==0.12.1
 + platformdirs==4.3.7
 + pluggy==1.5.0
 + pre-commit==4.2.0
 + pycodestyle==2.13.0
 + pyflakes==3.3.2
 + pylint==3.3.6
 + pytest==8.3.5
 + pyyaml==6.0.2
 + tomli==2.2.1
 + tomlkit==0.13.2
 + typing-extensions==4.13.2
 + virtualenv==20.30.0
```
> [!NOTE]
> `uv` downloads and installs Python installations itself. However, one can use an existing Python installation - https://docs.astral.sh/uv/guides/install-python/#using-existing-python-versions

We are now ready to activate our virtualenv and start developing
```shell
source .venv/bin/activate
```

#### Running tests
```shell
uv run pytest -v
```

#### Build (for distribution)
Update version number in `pyproject.toml` and run
```shell
uv build
```
This creates `mepo-<version>-py3-none-any.whl` and `mepo-<version>.tar.gz` in the `dist` directory
```
Building source distribution...
Building wheel from source distribution...
Successfully built dist/mepo-2.4.0.tar.gz
Successfully built dist/mepo-2.4.0-py3-none-any.whl
```
#### Publish (to pypi.org)
```shell
uv publish
```