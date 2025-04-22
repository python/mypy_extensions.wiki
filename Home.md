This is the wiki for `mypy_extensions`.

The releases can be found on PyPi project `mypy-extensions`: https://pypi.org/project/mypy-extensions/

# Release Instructions

* Create GitHub issue announcing the new release.
* Cut release branch `release-1.X.Y` from master (see [pyproject.toml](https://github.com/python/mypy_extensions/blob/master/pyproject.toml) for next version)
* On master, increment the version in [pyproject.toml](https://github.com/python/mypy_extensions/blob/master/pyproject.toml), keep `-dev` at the end.
* On the release branch, remove `-dev` from the version in [pyproject.toml](https://github.com/python/mypy_extensions/blob/master/pyproject.toml)
* Tag the release with `git tag x.y.z`
* Make sure you can build: `python3 -m pip install --upgrade build`
* Build: `python3 -m build`. (output is in folder `dist`)
* Make sure twine is installed: `python3 -m pip install --upgrade twine==6.0.1`.
(Note: twine version 6.1.0 has a bug. Once a newer version is released, remove the 6.0.1 version pin)
* Double check that [actions](https://github.com/python/mypy_extensions/actions) finished successfully for the new tag.
* Upload to pypi: `python3 -m twine upload dist/*`