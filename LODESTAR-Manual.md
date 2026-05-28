# LODESTAR v1.0

Written by T. Quinn Smith

Principal Investigator: Zachary A. Szpiech

The Pennsylvania State University

## Purpose

The following manual outlines the major use cases of LODESTAR and is not meant to present novel results. For results and reasoning behind analyses, please refer to LODESTAR's paper.

## Building

Precompiled executables are found in the **bin/** directory of the git repo.

### Building on Linux

Run command in LODESTAR directory:

```
make CC=gcc FC=gfortran CFLAGS="-c -Wall -g -I lib" LFLAGS="-g -o"
```

The compiled executable will be in the **bin/** directory.

### Building on MacOS

Ensure homebrew is install on macos. Then, install gcc:

```
brew install gcc
brew install gfortran
```

 Run command in LODESTAR directory:

```
make CC=$(ls /opt/homebrew/bin/ | grep '^gcc-..$') FC=gfortran CFLAGS="-c -Wall -g -I lib" LFLAGS="-g -o"
```

The compiled executable will be in the **bin/** directory.

### Install with Conda

```
conda install bioconda::lodestar
lodestar
```

## Options

```

LODESTAR v1.0
----------------------

Written by T. Quinn Smith
Principal Investigator: Zachary A. Szpiech
The Pennsylvania State University

Usage: lodestar [options] <input>.vcf.gz
Options:
   -o STR                  Output file basename.
                               Default <input>.
   -h INT                  Number of loci in a haplotype.
                               Default 1.
   -b INT                  The block size in base pairs.
                               Default 2 Mb.
   -k INT                  Dimension to project samples into. Must be less than number of samples.
                               Default 2. Must be less than number of samples in VCF.
   -y file.tsv             A n-by-k tsv file containing user defined coordinates.
                               The set of points to use in Procrustes analysis
   --geo                   If -y was used, then assume coordinates are (long, lat) in degrees and
                               convert to rectangular coordinates, where R = 6371000, using
                               (R * pi * sqrt(2) * long / 360, R * sqrt(2) * sin(lat))
   -t INT                  Number of threads to use in computation.
                               Default 1.
   -d INT                  Block is dropped if less than INT number of haplotypes are within block.
                               Default 1.
   --maf DOUBLE            Drops biallelic VCF records with a MAF less than threshold.
                               Default 0.05.
   --afMissing DOUBLE      Drops VCF records with fraction of genotypes missing greater than threshold.
                               Default 0.1
   -r INT                  Number of replicates for bootstrap. 0 for no bootstrap.
                               Default 1000.
   -s INT                  Number of blocks per replicate for bootstrap.
                               Default number of blocks in input.
```

## Output Files

**lodestar** produces two output files: a .tsv file and a .json file. Logging information is printed to stderr. The .tsv file contains a summary of the blocks, and the .json file contains the same information as the .tsv file but includes the transformed coordinates.

## Plots

**lodestar** comes with an R-script **lodestarPlots.R** that accepts LODESTAR's .json file. An optional pops.txt file can be supplied, containing the population name of the i'th sample on the i'th line of the file. The populations are used for coloring samples. The R-script should be easy to edit for your analyses.

```
lodestarPlots.R v1.0
----------------------

Written by T. Quinn Smith
Principal Investigator: Zachary A. Szpiech
The Pennsylvania State University

Usage: Rscript lodestarPlots.R [option] <blocks.json> (<pops.txt>)
       <block.json> is the JSON file produced by LODESTAR.
       <pops.txt> is optional. Labels sample by population.
Option:
-------
mds b i j              Plot component j v. component i of the b'th block.
target i j             Plot the centered and normalized components j v. i  of
                           points Procrustes is performed against.
global i j             Plot the centered and normalized components j v. i  of
                           the global relatedness plot.
axis i                 Plot the i'th component along the genome for each sample.
tvals                  Plot the t-statistic along the genome. Ignores <pops.txt>.
pvals                  Plot the p-values along the genome. Ignores <pops.txt>.
var                    Plot captured variance along the genome. Ignores <pops.txt>.
print b                Prints the coordinates of the b'th block. Ignores <pops.txt>.
```

## Examples

We provide examples of **lodestar**'s major use cases. We provide two example VCF files: **EUR_40_chr6.vcf.gz** and inv.vcf.gz. Both are found in the **examples/** directory of the git repo. **EUR_40_chr6.vcf.gz** contains the first 40MB on Chromosome 6 for 10 samples from each of the the FIN, GBR, IBS, and TSI populations. It is accompanied by **EUR_40_labels.txt**, which associates each sample with their respective population, and **EUR_40_target.tsv**, which associates each sample with the centroid of their country of origin in rectangular coordinates. The script **create_eur.sh** was used to create the three files. The file **AR_ST.vcf.gz** contains a subset of Chromosome 3 from two populations AR and ST from Fuller et al. The two populations differ by one inverted segment. 

### Genes that Mirror Geography

We run **lodestar** in 1MB blocks. Our target file is in longitude/latitude.

```
lodestar -o EUR_40_geo -b 1000000 -t 2 -y EUR_40_target.tsv  --geo EUR_40_chr6.vcf.gz
```

The resulting files are **EUR_40_geo.json** and **EUR_40_geo.tsv**. 

We view the centered and normalized rectangular coordinates from EUR_40_target.tsv that will be used in Procrustes analysis.

```
Rscript lodestarPlots.R targ 1 2 EUR_40_geo_windows.json EUR_40_labels.txt
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/3a86173f-19f2-40f3-a5d9-e2017cc68b1b" />



We visualize the Procrustes statistic along the segment with the following command.

```
Rscript lodestarPlots.R tvals EUR_40_geo_windows.json
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d15d532c-6411-4320-9c74-60289aba1284" />



We visualize the p-values along the segment with the following command.

```
Rscript lodestarPlots.R pvals EUR_40_geo.json
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/eeb1ac96-8762-4c49-87ef-2ac89318928a" />



We can search for the most significant window with the following command.
```
# tail -n +3 EUR_40_geo.tsv | sort -n -k 10 - | head -n 1
34	34	chr6	33000137	33996275	5294	5294	0.237489	0.405728	0.000999
```

We plot the first two axes of the 34'th window.

```
Rscript lodestarPlots.R mds 34 1 2 EUR_40_geo.json EUR_40_labels.txt
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d0607c4c-923a-48b3-ab3f-072c321f6b5e" />

### Regions that Preserve Population Stratification

By default **LODESTAR** performs Procrustes analysis against the genome-wide plot of relatedness. This identifies windows that preserve population stratification. Working off of the example above, we locate windows that preserve stratification between our group of European samples.

```
/bin/lodestar -o EUR_40 -b 1000000 -t 2 EUR_40_chr6.vcf.gz
```

The resulting files are **EUR_40.json** and **EUR_40.tsv**. 

We visualize the genome-wide relatedness plot.

```
Rscript lodestarPlots.R mds 0 1 2 EUR_40_windows.json EUR_40_labels.txt
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1a71597c-4c94-4319-a578-adb8d6d3f628" />



### Regions Lacking Structure

We change our block sizes to something more realistic.

```
lodestar -o EUR_40 -b 50000 -t 2 EUR_40_chr6.vcf.gz
```

We graph the proportion of captured variance along the segment.

```
Rscript lodestarPlots.R var EUR_40.json
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/566634d2-9d5d-4e1d-bc89-c2c14b70986f" />



Plot the region with the highest proportion of captured variance. The 377'th block. Proportion of captured variance of 0.800377 and a Procrustes statistic of 0.155165. This suggests the presence of structure dissimilar to the genome-wide structure.

```
Rscript lodestarPlots.R mds 377 1 2 EUR_40.json EUR_40_labels.txt
```
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/1c28d780-a942-430d-ab1f-89ecfe262e29" />



### Inverted Segments

We run lodestar in 10 KB blocks.

```
lodestar -b 10000 AR_ST.vcf.gz
```

We see separation between the two populations in the plot; however, the inferred differentiation extends beyond the boundaries of the inversion breakpoints. Population labels are stored in AR_ST_labels.txt.

```
Rscript lodestarPlots.R axis 1 AR_ST_windows.json AR_ST_labels.txt 
``` 
<img width="800" height="600" alt="image" src="https://github.com/user-attachments/assets/d364c400-4886-4922-ad54-5b1212f9ead4" />



### References

```
The 1000 Genomes Project Consortium. (2015). A global reference for human genetic variation. 
Nature. doi:https://doi.org/10.1038/nature15393

https://github.com/gavinr/world-countries-centroids

Fuller, Z. L., Haynes, G. D., Richards, S., & Schaeffer, S. W. (2017). Genomics of natural 
populations: evolutionary forces that establish and maintain gene arrangements in Drosophila 
pseudoobscura. Molecular Ecology, 26(23), 6539-6562.
```

## Citation

```
@article{smith2025evolutionary,
  title={Evolutionary Influences on Local Patterns of Genetic Relatedness},
  author={Smith, T Quinn and Rahman, Amatur and Schaeffer, Stephen W and Szpiech, Zachary A},
  journal={bioRxiv},
  pages={2025--05},
  year={2025},
  publisher={Cold Spring Harbor Laboratory}
}
```
