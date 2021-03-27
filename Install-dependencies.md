*nf-LO* relies on a large number of dependencies, and can be tricky to install all of them. 
We try to simplify the process for the users by providing 4 different ways of installing the dependencies natively supported:

## Anaconda
All dependencies can be installed through anaconda. This route is the easiest way, since it can be run directly from the github repository:
```
nextflow run evotools/nf-LO -profile test
```

## Run with docker
The dependencies can be run using docker. The docker image needs to be build locally using the Dockerfile in the folder as follow:
```
wget https://raw.githubusercontent.com/evotools/nf-LO/main/Dockerfile
wget https://raw.githubusercontent.com/evotools/nf-LO/main/environment.yml
docker build -t nflo:latest .
```

Then, you can run *nf-LO* as follow:
```
nextflow run evotools/nf-LO -profile test -with-docker nflo:latest
```

### Run with singularity
You can run the workflow using a singularity container. You need to build it first using the command:
```
wget https://raw.githubusercontent.com/evotools/nf-LO/main/singularity.def
wget https://raw.githubusercontent.com/evotools/nf-LO/main/environment.yml
singularity build nflo.sif singularity.def
```

Then, you can run the workflow as follow:
```
nextflow run evotools/nf-LO -profile test -with-singularity ${PWD}/nflo.sif
```

## Manual installation
This is the case the system doesn't support docker, singularity and anaconda.
It is possible to download all the dependencies through the script `install.sh`. 
The script will download all the dependencies in a local bin folder:
```
wget https://raw.githubusercontent.com/evotools/nf-LO/main/install.sh
chmod a+x ./install.sh
./install.sh
export PATH=$PATH:${PWD}/bin
```

This script will download a series of software and save them in the ./bin folder, including:
 1. [lastz](https://github.com/UCSantaCruzComputationalGenomicsLab/lastz)
 2. [blat](https://hgdownload.soe.ucsc.edu/admin/exe/linux.x86_64/blat/)
 3. [minimap2](https://github.com/lh3/minimap2)
 4. maf-convert from [last](http://last.cbrc.jp/)
 5. [GSAlign](https://github.com/hsinnan75/GSAlign)
 6. [CrossMap](http://crossmap.sourceforge.net/)
 7. [Graphviz](https://graphviz.org/)
 8. Many .exe files from the [kent toolkit](https://hgdownload.soe.ucsc.edu/admin/exe/): 
    1. axtChain
    2. chainAntiRepeat
    3. chainMergeSort
    4. chainNet
    5. chainPreNet
    6. chainStitchId
    7. chainSplit
    8. faSplit
    9. faToTwoBit
    10. liftOver
    11. liftUp
    12. netChainSubset
    13. netSyntenic
    14. twoBitInfo
    15. lavToPsl
    16. axtToMaf
    17. chainToAxt
    