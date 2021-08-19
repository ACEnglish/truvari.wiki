Extra dependencies need to be installed in order to run Truvari's CI/CD scripts. These scripts help ensure the tool's quality.

```
pip install pylint,anybadge,coverage
```

Check code formatting with 
```
python repo_utils/pylint_maker.py
```

Test the code and generate a coverage report with 
```
bash repo_utils/truvari_ssshtests.sh
```

More information soon.