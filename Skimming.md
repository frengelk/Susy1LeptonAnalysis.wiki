### # Susy1LeptonSkimmer

https://github.com/lucaswiens/Susy1LeptonSkimmer

## Some basics about how the code works
The Susy1LeptonSkimmer takes nanoAOD samples and processes them by:
* Applying a baseline selection and creating a cutflow
* Storing the output in an electron, muon and inclusive lepton channel
* Applying JEC and JER
* Calculating the SF for MC (both FullSim and FastSim)

The code is organized as follows.
The event loop is written in [bin/main.cc](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/bin/main.cc). It takes arguments from the command line and initializes all relevant classes. Generally speaking, the event loop executes the ```Produce``` function of each producer and applies the object selection and relevant corrections.
The event information is read by the [interface/DataReader.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/interface/DataReader.h) class. Its members are of type ```TLeaf``` that correspond to the branches in the input root file.
For example, ```TLeaf *muonPtLeaf``` gets the information from the ```"Muon_pt"``` branch. There are three steps to get the values of the i-th muon which are executed by the functions ```SetEntry```, ```ReadMuonEntry``` and ```GetMuonValies```.
```SetEntry``` sets the entry to the current eventnumber. The ```ReadMuonEntry``` tells the leafs the current entry and ```GetMuonValues``` will the the values of the i-th muon and store them (e.g. the $p_T$ of the muon is stored in the ```muonPt``` member.
The Producers will check the object selection cuts and store the objects that pass them in the [interface/Susy1LeptonProduct.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/interface/Susy1LeptonProduct.h) class. This is just a class that holds information for the output file and is passed to each producer. So if you need the muon information in the ```JetProducer```, then you get it from the Susy1LeptonProduct class.

The skimmer is written in a very versatile way as it read the object definition and baseline selection (and paths to other files that are required, such as the json files with the scale factors) from two configuration files in the json format.
The first [data/config/config.json](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/data/config/config.json) defines the baseline selection and names that can be stored in the output. Additionally, it defines the object selection. If you want to define a new object, then you will need to add it to the [```AddCut```](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/src/CutFlow.cc#L23-L58) function of the [interface/CutFlow.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/interface/CutFlow.h) class knows about the object to apply the appropriate cuts (add a check that ```part``` is the same as the name of your new object and copy the lambda function of the other cuts, while also changing the label and variable on which the cut is applied.
The other config file is the [data/config/scaleFactor.json](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/data/config/scaleFactor.json) which basically stores the file locations of json and root files that are used during the production. Namely, these files are used for the JEC, JER,  Rochester corrections and scale factor calculations.

## How to use the Skimmer
The checkout works by simply using the checkout script.
```
curl -LO https://raw.githubusercontent.com/lucaswiens/Susy1LeptonSkimmer/master/scripts/checkout
source checkout
```

The sample lists can be prepared by using the [createSampleList](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/scripts/createSampleList) script.
```
#The argument is the name of the era, i.e. 2016preVFP, 2016postVFP, 2017 and 2018
createSampleList 2017
```
This will create text files in your current directory with lists of the dataset names from DAS.

You will also need the cross sections which you can get via the ```python/xsec.py``` script. However this is not fully automated. You will need to look for the samples on https://cms-gen-dev.cern.ch/xsdb/ and download the json files by hand.
This might be updated in the future.



### Running the Skimmer
#### Voms Proxy
In order to access files from the `dcache`, you will need a valid voms proxy. Note that the script EXPECTS the grid certificate to lie in the `DUST` user directory and be called x509up: `/nfs/dust/cms/user/$USER/x509up`

For this, adding the following to your ```~/.bashrc``` can be useful. 
```
export X509_USER_PROXY=/nfs/dust/cms/user/$USER/x509up
alias myvomsproxyinit='voms-proxy-init --voms cms --valid 168:00'
```
If you encounter problems with reading files from dcache, it might be solved by using:
```
voms-proxy-init -voms cms -rfc
```
#### Running manually
If you want to call the skimmer manually by yourself on one file for testing, you will use the following command.
```
NanoSkim inputFile.root outputFile.root era runPeriod isFastsim xSection numberOfEvents
```
The arguments have to be either of these:

1. year : 2016PreVFP, 2016PostVFP, 2017 or 2018.
2. runPeriod is a single character to tell the program whether the input file is observed data, simulated Monte Carlo simulation (MC) or fastsim
 * Data : A-H
 * MC : M
 * FastSim : S
4. xSection is a floating point number corresponding to the cross section of your MC or 1 for data
5. numberOfEvents is an optional argument in case you don't want to run over the whole file for faster testing

### Job submission via HTC
Again, you will need an active voms proxy for this to work.
Job submission is very easy and automated by [python/createBatch.py](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/python/createBatch.py) :
```
python3 python/createBatch.py -i data/samples/MC.txt
```
 - this creates the file `condor.submit` which can be submitted to HTCondor via `condor_submit condor.submit`. under the hood the submit files uses `produceSkim` with the selected samples. *The program will not automatically submit the jobs for you. But it will tell you how to submit them*.
For processing observed data you would switch the input file to ```data/samples/Data.txt```.


There is two more scripts revelant to job submission.
The first one is [resubmitHTC](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/scripts/resubmitHTC) and it look at your output to see which jobs failed. It gets the relevant arguments for those jobs, recreates a new argument file and resubmits your jobs automatically. This is a fairly old script. It should generally still work but might some tweaks.
The second one is [mergeit](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/scripts/mergeit) which checks all files in the current directory (TODO should only check root files), creates a subdirectory and merges the files to merges them using ```hadd``` to make all output files roughly the same size. It does not automatically delete your unmerged files. This is also an old script but it should work generally speaking.

## How to maintain the Skimmer

In order to maintain the skimmer on needs to reference the relevant twikis:
The best starting point would be
<br>
Ultra Legacy Instructions: https://twiki.cern.ch/twiki/bin/view/CMS/PdmVRun2LegacyAnalysis
<br>
Susy Specific Instructions: https://twiki.cern.ch/twiki/bin/view/CMS/SUSRecommendations18#SUSY_recommendations_for_analyse
<br>
Summary Table for SUSY analsys:
https://twiki.cern.ch/twiki/bin/view/CMS/SUSRecommendationsRun2Legacy

They contain most of the links to the required configuration of JEC, SF and everything else one needs for a SUSY analysis.
The UL instruction are most up to date while the SUSY specific instructions are still the same.

For UL, the 2016 era was split into preVFP and postVFP which used a different track reconstruction.
But it would be too easy if there was one name for one thing, thus everyone refers to it by a different name to keep you on your toes.
* pre-VFP aka HIPM aka APV 
* postVFP, no-HIPM, no-APV which is just default track construction

More Detais:
<br>
Generic Information: https://twiki.cern.ch/twiki/bin/view/CMS/PdmVDatasetsUL2016
<br>
Detailed Talk: https://indico.cern.ch/event/856064/

## How to include new variables and store them
This will be explained on the example of adding the ```caloMet``` quantity:
First, you need to define a private ```TLeaf*``` pointer analogously to the other TLeafs in [DataReader.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/interface/DataReader.h#L49):
```
TLeaf *caloMetPtLeaf
```

Then you will need to define a public member (an attribute of the class) as ```float```, ```bool``` or ```int``` inside the [DataReader.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/interface/DataReader.h#L127) to store the value:
```
float caloMetPt;
```

The naming convention is to use the same name for the ```TLeaf``` pointer and the pubilc ```float``` (or which type is relevant to you), except that the ```TLeaf``` has Leaf as a suffix in its name.

Now you will need to assign the TLeaf the branch from the input file, so it knows which values to read in [DataReader.cc](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/src/DataReader.cc#106)
```
caloMetPtLeaf  = inputTree->GetLeaf("MET_pt");
```
https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/master/src/DataReader.cc#L105

Now we need to define a function that will tell the leaf the current event.
The ```DataReader``` knows the current event number as it is passed in the event loop of [main.cc](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/bin/main.cc#168)
These functions are always called ```ReadXEntry``` where X stands for the related object whose values will be read.
For example the [ReadJetEntry](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/src/DataReader.cc#L268-L295) reads assigns the entry for all jet related ```TLeaf```s.
Now it depends on the kind of branch you are reading.
In root there are branches that store 1 value per event, such as the number of jets or the caloMetPt.
These values will be read out right after the entry is assigned.
```
caloMetPhiLeaf->GetBranch()->GetEntry(entry);
caloMetPhi = caloMetPhiLeaf->GetValue();
```

For other values such as the ```jetPt```, there are multiple jets per event and its values are stored in an array.
In these cases a second function called ```GetXValues``` is created and again X stands for the relevant object.
The [GetJetValues(const int &index)](ttps://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/src/DataReader.cc#L297-L310) will read out the jet corresponding to the given index.
Typically there should already be a function where you can simply add the readout of a new variable.
If there is none, one has to declare the two new ReadXEntry and GetXValues functions in the [DataReader.h](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/interface/DataReader.h#L145-L147) and define it as discussed in [DataReader.cc](https://github.com/lucaswiens/Susy1LeptonSkimmer/blob/ca70d33265e5bbdd8dabde3709017727dabb5021/src/DataReader.cc).

Now these functions can be called inside the Producers by calling ```dataReader.ReadXEntry();``` before the object loop starts and then ```dataReader.GetXValues(iX);``` inside the object loop, where iX is the object index.
The values can then be accessed by calling the public member you created, e.g. ```dataReader.caloMetPt```. Note that the ```DataReader``` only stores the most recently read values, so ```dataReader.jetPt``` corresponds to the ```jetPt``` of the current jet inside your jet loop.

For example, look at this commit: https://github.com/lucaswiens/Susy1LeptonSkimmer/commit/097b68c51b022f4d420ebc4ea8ab246f050f6b44

TODO:
* Write about how to store variables using the Susy1LeptonProduct