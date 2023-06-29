Build
```
cd docs
rm -rf build _api
sphinx-build -b html . ./build
```

Install
```
pip install -e '.[docs]'
```