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
export X509_USER_PROXY=/afs/desy.de/user/k/kaechben/.globus/x509up
cd /nfs/dust/cms/user/$USER
```
or to be a bit more efficient: create a script `.singrc` in your home directory containing previous lines and define an alias in the .bashrc file:
alias singularity='apptainer shell --cleanenv --contain --bind /afs:/afs --bind /nfs:/nfs --bind /pnfs:/pnfs --bind /cvmfs:/cvmfs /cvmfs/grid.desy.de/container/sl6; source  ~/.singrc'
This starts a singularity shell, loads all the setup command necessary and goes to your DUST folder.

If you want to run e.g. MC production in sl6 - you need build the cmssw (corresponds to `cmsrel/scram p CMSSW CMSSW_9_4_12`) and if you add your own stuff (as for example cmsrun fragments also the run the `scram b`) in singularity
Also the cmsrun commands need to be ran in the singularity container, otherwise you get a segmentation fault without any traceback 