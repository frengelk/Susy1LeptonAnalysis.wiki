Important links for using singularity (or also known by the worse name apptainer because of licencing bs) in case you need a SL6 environment.
https://confluence.desy.de/pages/viewpage.action?pageId=109153827

To start the singularity environment:
```
apptainer shell --cleanenv --contain --bind /afs:/afs --bind /nfs:/nfs --bind /pnfs:/pnfs --bind /cvmfs:/cvmfs /cvmfs/grid.desy.de/container/sl6
```

To be able to use cmssw modules:
```
source /etc/profile
module use -a /afs/desy.de/group/cms/modulefiles/
module load cmssw
```

You only need to use singularity for compiling with ```scram b``` or setting up a cmssw environment with a command like ```cmsenv ...```. Execution of commands should work on SL7 und job submission has do be done outside of singularity.