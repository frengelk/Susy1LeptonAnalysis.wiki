# TODO 

# task template
```shell
class Template(DatasetTask, law.LocalWorkflow, HTCondorWorkflow): #define class Name and from which basetaks to inherit
    def requires(self):
        return TestDummy.req(self, random_number=int(number), workflow="local") #which task produces input, also possible to construct dict here, give keywords to task if you want to require special configuration

    def create_branch_map(self): #for HTCondor submission
        return {i: x for i, x in enumerate(self.x)} 

    def output(self): 
        return self.local_target("x_{}_{}.json".format(self.iteration, self.branch)) #Where to write the output to. Each file needs a local_target(), and the most common data types (.json, .npy) are recognized by self.dump()

    def run(self): # magic happens here
        inp = self.input().load() #load inputs, if requires is a dict, you need to subscribe, if HTCondor input, you need to access collection
        self.output().dump({"x": 1}) #save output
```

# dataset/process template
to be added in the respective config file

```shell
cfg.add_process( #Overall process, we add subprocesses
        "TTJets", #Summary name
        100, #ID, each overall process start with a new multiple of 100
        label=r"TT+Jets", 
        label_short="TTJ",
        color=(0, 0, 255), #colour for plotting
        processes=[ #here we collect sub processes
            od.Process(
                "TTJets_sl_fromtbar",
                102, #we count the subprocesses by main ID+1..2..3 etc.
                label=r"TTJets sl tbar",
                xsecs={
                    13: sn.Number(182.18), #define theoretical xsec on each process
                },
            ),
         ]
```

```shell
cfg.add_dataset(
        "TTJets_sl_fromtbar", # custom name, same as respective process
        1102, #custom ID -> important: we always link process and dataset by the same ID, except the leadaing 1
        campaign=campaign,
        keys=[ 
        ],
    )
```

# variable template

to added into the e.g. 0b/config

```shell
    cfg.add_variable(
        name="METPt", #name that we use to access it
        expression="METPt", #expression used in the coffea selection -> important: has to be the same name here as in code, otherwise not_defined error
        binning=(50, 0.0, 1000), #for plotting
        unit="GeV", #plotting
        x_title=r"$p_{T}^{miss}$", #Name in Latex
    )
```
