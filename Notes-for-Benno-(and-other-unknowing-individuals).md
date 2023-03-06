first steps:
run ```law run 0b.WriteConfigData --local-scheduler --version test_benno --directory-path /nfs/dust/cms/user/kaechben/Susy1LeptonSkimmer/CMSSW_12_1_0/Batch/2023_02_27/2017/merged_T5qqqqVV/```
Which creates the config for the analysis
The run:
```
law run 0b.WriteDatasetPathDict --version test_$USER --local-scheduler --year 2017 --directory-path $PATH_TO_SKIMMED_FILE_DIRECTORY
```
This creates the a dict with the path to all used files.
Next is

```
law run 0b.CoffeaProcessor --version test_benno --local-scheduler --year 2017 --processor ArrayExporter --lepton-selection Muon --workflow local
```
which creates the numpy arrays with All selected variables