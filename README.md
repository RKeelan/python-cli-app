# python-cli-app cookiecutter template

[![Tests](https://github.com/RKeelan/python-cli-app/actions/workflows/test.yml/badge.svg)](https://github.com/RKeelan/python-cli-app/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/RKeelan/python-cli-app/blob/master/LICENSE)

Cookiecutter template for creating new [Click](https://click.palletsprojects.com/) command-line tools.

## What you get

- Click, pytest with coverage, Ruff, Pyright and pre-commit
- GitHub Actions workflows for tests, Claude Code and (optionally) PyPI publishing
- Dependabot

## Usage

```
$ uvx cookiecutter gh:RKeelan/python-cli-app
  [1/8] title (): Demo App
  [2/8] description (): Demonstration of https://github.com/RKeelan/python-cli-app
  [3/8] app_name (DemoApp):
  [4/8] package_name (demo-app):
  [5/8] package_folder (demo_app):
  [6/8] Select publish_to_pypi
    1 - y
    2 - n
    Choose from [1/2] (1):
  [7/8] github_username (RKeelan):
  [8/8] author_name (R. Keelan):
```

This creates a `DemoApp` directory. The app name defaults to the title without its spaces.

To push the project to a new GitHub repository:

```bash
cd DemoApp
git init -b main
git add .
git commit -m "Initial structure from template"
gh repo create DemoApp --source . --description "<description>" --public --push
```

## Development

```bash
uv sync --all-extras
uv run cookiecutter . -o <directory>  # Generate a project from this checkout
uv run python -m pytest               # Run the template's tests
```
