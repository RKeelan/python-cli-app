# {{ cookiecutter.app_name }}

{% if cookiecutter.publish_to_pypi == "y" %}[![PyPI](https://img.shields.io/pypi/v/{{ cookiecutter.package_name }}.svg)](https://pypi.org/project/{{ cookiecutter.package_name }}/)
{% endif %}{% if cookiecutter.github_username %}[![Changelog](https://img.shields.io/github/v/release/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}?include_prereleases&label=changelog)](https://github.com/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}/releases)
[![Tests](https://github.com/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}/actions/workflows/test.yml/badge.svg)](https://github.com/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}/actions/workflows/test.yml)
[![License](https://img.shields.io/badge/license-Apache%202.0-blue.svg)](https://github.com/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}/blob/master/LICENSE){% endif %}

{{ cookiecutter.description }}

## Development

```powershell
git clone https://github.com/{{ cookiecutter.github_username }}/{{ cookiecutter.app_name }}.git
cd {{ cookiecutter.app_name }}
uv sync --all-extras                 # Install dependencies
.venv\Scripts\activate.ps1           # Linux and macOS: source .venv/bin/activate
pre-commit install                   # Install Git hooks
{{ cookiecutter.app_name }} --version
ruff format . && ruff check --fix .  # Format and lint
pyright                              # Type check
python -m pytest --cov={{ cookiecutter.package_folder }}
```
