# Releasing new versions

For now it's pretty simple. If it's a change you want to signal to users in any way, bump the release via hatch. From the checked out repo, do e.g.

```shell
hatch version micro
```

This would, for example, update the project version from `0.0.1` to `0.0.2`, or from `0.0.9` to `0.0.10`. It will update your local copy of `__about__.py`, so you'll want to commit & push that, alongside the other changes.

You can also use `hatch version` to [make more significant releases](https://hatch.pypa.io/latest/version/), but you'll want to be clear what you're doing.
