# Testing & coverage

## Code formatting etc.

Note: in order to pass CI, you'll also need to be lint clean. From the project dir you can just do:

```sh
ruff .
```

Our project code convention settings are in `pyproject.toml`. Of course you'll need ruff installed. `pip install ruff` should do the trick.

## Automated testing & coverage

We use [pytest](https://docs.pytest.org/), [pytest-cov](https://pytest-cov.readthedocs.io/) and [pytest-mock](https://pytest-mock.readthedocs.io/)

```sh
pip install pytest-cov
```

To run the coverage tests:

```sh
pytest --cov=ogbujipt test
```

You can also get other report formats by using e.g. `--cov-report=html`

[A really nice guide to pytest-mock](https://changhsinlee.com/pytest-mock/)

# Releasing new versions

For now it's pretty simple. If it's a change you want to signal to users in any way, bump the release via hatch. From the checked out repo, do e.g.

```shell
hatch version micro
```

This would, for example, update the project version from `0.0.1` to `0.0.2`, or from `0.0.9` to `0.0.10`. It will update your local copy of `__about__.py`, so you'll want to commit & push that, alongside the other changes.

You can also use `hatch version` to [make more significant releases](https://hatch.pypa.io/latest/version/), but you'll want to be clear what you're doing.

## Release on Github

Pre-checklist:

* Update CHANGELOG.md check README.md
* Make sure tip of main is passing CI

https://github.com/uogbuji/OgbujiPT/releases and add a new release.

Set the version number (e.g. `0.3.0`) as the release name, and select to create a new tag and use the same version number. You should be able to paste in the description from CHANGELOG.md. Then click Publish.

## Release on PyPI

https://pypi.org/project/OgbujiPT/0.3.0/

First, Build a .whl
```sh
python3 -m build -w
```

You have to have [twine](https://twine.readthedocs.io/en/stable/) installed

```sh
pip install twine
```

You also need a [`~/.pypirc` file](https://packaging.python.org/en/latest/specifications/pypirc/) with your PyPI account details.

Then the actual upload:

```sh
twine upload dist/*
```