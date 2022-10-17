## Projects using flake8-force

* [glotzerlab/freud](https://github.com/glotzerlab/freud)
* [Synss/python-mbedtls](https://github.com/Synss/python-mbedtls)
* [matplotlib/matplotlib](https://github.com/matplotlib/matplotlib)

## Release Steps

* Bump version in `src/flake8_force/_version.py`.
* Bump copyright year in `LICENSE`.
* Make archives (sdist and wheel) and upload.

```sh
pip install -U pip setuptools twine
python setup.py sdist bdist_wheel
twine upload dist/*
```