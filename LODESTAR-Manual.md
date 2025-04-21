# LODESTAR v1.0

Written by T. Quinn Smith

Principal Investigator: Zachary A. Szpiech

The Pennsylvania State University

## Building

Precompiled executables are found in the /bin directory of the git repo.

### Building on Linux

Run command in LODESTAR directory:

```
make
```

The compiled executable will be in the **/bin** directory.

### Building on MacOS

Ensure gcc is installed using homebrew. Run command in LODESTAR directory:

```
make $(CC=$(ls /opt/homebrew/bin/ | grep '^gcc-..$')
```

The compiled executable will be in the /bin directory.

## Options

```
Usage: lodestar [options] -w <WINDOW_SIZE> -s <STEP_SIZE> -i <input.vcf.gz> -o <outputBasename>
Options:
   --help                  Prints help menu and exits.
   --version               Prints version number and exits.
   -i file.vcf.gz          Path to input VCF file.
   -o STR                  Output base names for files.
   -h INT                  Number of loci in a haplotype.
                               Default 1. Not used when --global is set.
   -w INT                  Number of haplotypes in a window.
                               Must be set by user. Not used when --global is set.
   -s INT                  Number of haplotypes to increment the sliding window.
                               Must be set by user. Not used when --global is set.
   -k INT                  Dimension to project samples into. Must be less than number of samples.
                               Default 2. Must be less than number of samples in VCF.
   --threads INT           Number of threads to use in computation.
                               Default 1
   --dissimilarity         Compute dissimilarity between sets of points instead of similarity.
   --noTransform           Do NOT transform points during Procrustes analysis.
   --global                Compute only the global set of points.
                               Ignores windowing parameters.
   --target file.tsv       A n-by-k tsv file containing user defined coordinates to use in Procrustes analysis.
   --maf DOUBLE            Drops biallelic VCF records with a MAF less than threshold.
                               Default 0.05
   --afMissing DOUBLE      Drops VCF records with fraction of genotypes missing greater than threshold.
                               Default 0.1
   --gap INT               Drops window if window covers more than gap value in basepairs.
                               Default 1000000
```

## Output Files

**lodestar** produces three output files: a log file, a file with the "_summary.tsv" suffix, and a file with the "_windows.json" suffix. The log file contains progress updates for the sliding window as the program runs, the summary file contains the covariance and Procrustes statistic for each window, and the windows file contains the information included in the summary file in addition to the dimension reduced points for each window, as well as the parameters used to run **lodestar**. In the windows file, the 0th window is the global window.

## Plots

**lodestar** comes with an R-script **lodestarPlots.R** that accepts the .json file created by a run of **lodestar** to useful plots. An optional pops.txt file can be supplied, containing the population name of the i'th sample on the i'th line of the file. The populations are used for coloring samples with the **mds** and **axis** options. The R-script should be easy to edit for your analyses.

```
Usage: Rscript lodestarPlots.R [option] <windows.json> (<pops.txt>)
       <windows.json> is the JSON file produced by LODESTAR.
       <pops.txt> is optional. Labels sample by population.
option:
-------
mds w i j              Plot component j v. component i of the w'th window.
axis i                 Plot the i'th component along the genome for each sample.
tvals                  Plot the t-statistic along the genome. Ignores <pops.txt>.
covar                  Plot the variance along the genome. Ignores <pops.txt>.
print w                Prints the coordinates of the w'th window. Ignores <pops.txt>.
```

## Examples

We provide examples of **lodestar**'s major use cases. The **lodestar** output files for the examples below can be found in the /examples directory of the git repo. Decompress them before use.

### Genes that Mirror Geography

### Genes that Preserve Population Stratification

### Regions under Positive Selection

We have all markers on Chromosome 6 of the YRI individuals from the 1000 Genomes Project in YRI_chr6.vcf.gz. We run **lodestar** with windows of 1000 single locus haplotypes and a step size of 500 haplotypes.

```
lodestar -i YRI_chr6.vcf.gz -o YRI_chr6 -w 1000 -s 500 --threads 2 --maf 0
```

The resulting **YRI_chr6_windows.json** file is used to create the plot below. We see a clear peak in covariance around the MHC-complex.

```
Rscript lodestarPlots.R covar YRI_chr6_windows.json 
```

![image](https://github.com/user-attachments/assets/88490e13-d508-487f-bc15-b5bb0525ee05)

### Inverted Segments

Consider Chromosome 3 from Fuller et al. We create a VCF file with the samples from the AR, CH, PP, ST, and SL populations and name is dpse3_subset.vcf.gz. Also, we store the population labels for each sample in dpse3_subset_labels.txt. We run **lodestar** using non-overlapping, 1000 single locus haplotype windows. We do not transform the local relatedness plots during Procrustes analysis because we want to observe the variation in the first component along the genome for each sample. 

```
lodestar -i dpse3_subset.vcf.gz -o dpse3_subset -w 1000 -s 1000 --noTransform
```

The output file is **dpse3_subset_windows.json**. First, we graph the first component for each sample along Chromosome 3 and color each sample according to population.

```
Rscript lodestarPlots.R axis 1 dpse3_subset_windows.json dpse3_subset_labels.txt
```
![image](https://github.com/user-attachments/assets/e64f46db-48f1-4210-bf2d-bcaf9865deff)

Next, we graph the covariance of each local plot along Chromosome 3. 

```
Rscript lodestarPlots.R covar dpse3_subset_windows.json
```
![image](https://github.com/user-attachments/assets/c860abc4-cda9-41b7-9ead-f13671f435a6)

We omit the vertical bars that indicate breakpoint positions to maintain simplicity. We see clear evidence of inverted segments in both graphs.

### Computing Global Only

In many cases, we may just be interested in the genome-wide relatedness plot. We disable windowing and only calculate the genome-wide relatedness plot with the **--global** option. We show how to calculate the global genome-wide relatedness plot with **lodestar** from the set of European samples, and then, we plot the MDS plot with the samples colored according to population. 
```
lodestar -i EUR.vcf.gz -o EUR_global --global --threads 4 --target EUR_target.tsv
Rscript lodestarPlots.R mds 0 1 2 EUR_global_windows.json EUR_labels.txt
```
![image](https://github.com/user-attachments/assets/bd22b444-2486-44e2-8053-bad9368b3c96)

### References

```
The 1000 Genomes Project Consortium. (2015). A global reference for human genetic variation. 
Nature. doi:https://doi.org/10.1038/nature15393

Fuller, Z. L., Haynes, G. D., Richards, S., and Schaeffer, S. W. (2017). Genomics of natural
populations: evolutionary forces that establish and maintain gene arrangements in drosophila
pseudoobscura. Molecular Ecology. doi:https://doi.org/10.1111/mec.14381
```

## Citation
