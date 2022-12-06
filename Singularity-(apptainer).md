Important links for using singularity (or also known by the worse name apptainer because of licencing bs) in case you need a SL6 environment.
https://confluence.desy.de/pages/viewpage.action?pageId=109153827

To start the singularity environment:
```
apptainer shell --cleanenv --contain --bind /afs:/afs --bind /nfs:/nfs --bind /pnfs:/pnfs --bind /cvmfs:/cvmfs /cvmfs/grid.desy.de/container/sl6
```
In this run the following lines:
```
export SCRAM_ARCH=slc6_amd64_gcc630
source /etc/profile
source /cvmfs/grid.desy.de/etc/profile.d/grid-ui-env.sh
source /cvmfs/cms.cern.ch/cmsset_default.sh
module use -a /afs/desy.de/group/cms/modulefiles/
module load cmssw
export X509_USER_PROXY=$HOME/.globus/x509up
```
This makes cmssw available. 
If you want to run e.g. MC production in sl6 - you need build & use the cmssw in singularity 