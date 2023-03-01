first steps:
This creates the a dict with the path to all used files
```
law run 0b.WriteDatasetPathDict --version test_$USER --local-scheduler --year 2017 --directory-path $PATH_TO_SKIMMED_FILE_DIRECTORY
```
This creates the arrays
```
law run 0b.CoffeaProcessor --version test_benno --local-scheduler --year 2017 --processor ArrayExporter --lepton-selection Muon --workflow local
```