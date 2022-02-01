If you want to add datasets, add the corresponding processes, then map them.

Writes the config/datasets.py, taken from previously skimmed files
```shell
law run mj.WriteConfigData --local-scheduler --version dev1
```

Creating fileset (loops over all datasets)
```shell
law run mj.WriteFileset --local-scheduler --version dev1
```

Histogram the files and save as coffea.hists

This includes a Hstogram for every category-variable-dataset combination.
```shell
law run mj.CoffeaProcessor --version dev1 --local-scheduler (--processor Histogramer|ArrayExporter)
```
Debug the selection and processor
```shell
law run mj.CoffeaProcessor --version test1 --local-scheduler --debug --workflow local (--processor Histogramer|ArrayExporter)
```

Plotting of hists into a pdf, log scale allows for y-axis change

Groups subprocesses into parents, seperate plots for category-variables

Unblinded keyword allows for addition of data points and adds a ratio plot of backgrounds to data

```shell
law run mj.PlotCoffeaHists --version dev1 --local-scheduler (--log-scale) (--unblinded) 
```

Save variables into arrays for later computation, can be investigated by ArrayPlotting
```shell
law run mj.CoffeaProcessor --version dev1 --local-scheduler --processor ArrayExporter
```

transfer coffea hists to hists in a root file
```shell
law run 0b.GroupCoffeaProcesses --version test1 --local-scheduler
```

Modify produced numpy arrays, e.g. for DNN
```shell
law run 0b.ArrayNormalisation --version testDNN --local-scheduler
```

Use the numpy arrays to train a deep neural network, currently fully connected feed forward
Keywords include options for layers, nodes, dropout, epochs and more (look in basetasks.DNNTask)
```shell
law run 0b.DNNTrainer --version test1 --local-scheduler --workflow local --dropout 0.2 --n-nodes 128 --n-layers 3 --epochs 100 
```



helpful to kill local jobs still running somewhere
```shell
--cleanup-jobs
```
