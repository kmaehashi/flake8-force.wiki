Welcome to the flake8-force wiki!

## Release Steps

* Bump version in `src/flake8_force/_version.py`.
* Bump copyright year in `LICENSE`.
* Make archives and upload.

```sh
pip install -U pip setuptools twine
python setup.py sdist bdist_wheel
twine upload dist/*
```