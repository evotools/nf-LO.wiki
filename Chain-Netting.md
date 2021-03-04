# Chain/net generation
The process of chain/netting takes the alignments generated in the previous stage, convert and combine them into a single chain file that is then refined:
1. Alignments to psl: this largely depends on the output type of the aligner, and so there is not a unique tool to do this
2. Generate chain: use axtChain to generate the chain file; the configuration change depending on the distance of the genomes 
2. Filter out repetitive blocks (ChainAntiRepeat)
3. Remove chains that can't be netted, and create the net file (chainPreNet/chainNet)
4. Add synteny info to the net file using netSyntenic (optional, can be turned off by `--no_netsynt`)
5. Subset the chain using the net file (chainNetSubset)

## Pre-sets and custom configuration
The software uses several presets for the generation of the chain/net files. 

If you use aligners like lastz and minimap2, it will use netSyntenic to refine the results, whereas using blat and GSAlign won't use it. 

Another important factor is the generation of the chain file through axtChain. The software uses a series of presents, based on the aligner and distance configuration provided:


|   Aligner |       Preset      |   Aligner settings    |   axtChain    |
|-----------|-------------------|-----------------------|---------------|
| lastz     |       near        | B=0 C=0 E=150 H=0 K=4500 L=3000 M=254 O=600 T=2 Y=15000 | -minScore=5000 -linearGap=medium |
|           |       medium      | B=0 C=0 E=30 H=0 K=3000 L=3000 M=50 O=400 T=1 Y=9400  | -minScore=3000 -linearGap=medium |
|           |       far         | B=0 C=0 E=30 H=2000 K=2200 L=6000 M=50 O=400 T=2 Y=3400  | -minScore=5000 -linearGap=loose |
| blat      |       near        | -t=dna -q=dna -fastMap -noHead -tileSize=11 -minScore=100 -minIdentity=98 | -minScore=5000 -linearGap=medium |
|           |       medium      | -t=dna -q=dna -fastMap -noHead -tileSize=11 -stepSize=11 -oneOff=0 -minMatch=2 -minScore=30 -minIdentity=90 -maxGap=2 -maxIntron=75000 | -minScore=3000 -linearGap=medium |
|           |       far         | -t=dna -q=dna -fastMap -noHead -tileSize=12 -oneOff=1 -minMatch=1 -minScore=30 -minIdentity=80 -maxGap=3 -maxIntron=75000 | -minScore=5000 -linearGap=loose |
|           |       balanced    | -fastMap -tileSize=12 -minIdentity=98 |   -minScore=5000 -linearGap=medium    |
| minimap2  |       near        | -cx asm5 | -minScore=5000 -linearGap=medium |
|           |       medium      | -cx asm10 | -minScore=3000 -linearGap=medium |
|           |       far         | -cx asm20 | -minScore=5000 -linearGap=loose |
| GSAlign   |       near        | -sen -idy 80 | -minScore=5000 -linearGap=medium |
|           |       medium      | -sen -idy 75 | -minScore=3000 -linearGap=medium |
|           |       far         | -sen -idy 70 | -minScore=5000 -linearGap=loose |
|           |       same        | -sen | -minScore=5000 -linearGap=medium |

It is possible to switch off netSyntenic by using the `--no_netsynt` flag.
It is also possible to specify custom axtChain parameters using the flag `--chainCustom`:
```
nextflow run evotools/nf-LO --igenome_source GRCh37 --igenome_target GRCh38 --chainCustom '-minScore=5000 -linearGap=medium'
```  

