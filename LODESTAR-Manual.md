# LODESTAR v1.0

Written by T. Quinn Smith

Principal Investigator: Zachary A. Szpiech

The Pennsylvania State University

## Building

Precompiled executables are found in the **bin/** directory of the git repo.

### Building on Linux

Run command in LODESTAR directory:

```
make
```

The compiled executable will be in the **bin/** directory.

### Building on MacOS

Ensure homebrew is install on macos. Then, install gcc:

```
brew install gcc
```

 Run command in LODESTAR directory:

```
make CC=$(ls /opt/homebrew/bin/ | grep '^gcc-..$')
```

The compiled executable will be in the **bin/** directory.

## Options

```
Usage: lodestar [options] -w <WINDOW_SIZE> -s <STEP_SIZE> -i <input.vcf.gz> -o <outputBasename>
Options:
   --help                  Prints help menu and exits.
   --version               Prints version number and exits.
   -i file.vcf.gz          Path to input VCF file.
   -o STR                  Output base names for files.
   -h INT                  Number of loci in a haplotype.
                               Default 1.
   -w INT                  <WINDOW_SIZE> Number of haplotypes in a window.
                               Must be set by user. Not used when --global is set.
   -s INT                  <STEP_SIZE> Number of haplotypes to increment the sliding window.
                               Must be set by user. Not used when --global is set.
   -k INT                  Dimension to project samples into. Must be less than number of samples.
                               Default 2. Must be less than number of samples in VCF.
   --threads INT           Number of threads to use in computation.
                               Default 1
   --dissimilarity         Compute dissimilarity between sets of points instead of similarity.
   --noTransform           Do NOT transform points during Procrustes analysis.
   --global                Compute only the global set of points.
                               Ignores windowing parameters.
   --target file.tsv       A n-by-k tsv file containing user defined coordinates.
                               All local relatedness plots will be compared to this set of points in
                               Procrustes analysis.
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
targ i j               Plot the centered and normalized components j v. i  of
                           points Procrustes is performed against.
axis i                 Plot the i'th component along the genome for each sample.
tvals                  Plot the t-statistic along the genome. Ignores <pops.txt>.
sigma                  Plot sigma along the genome. Ignores <pops.txt>.
print w                Prints the coordinates of the w'th window. Ignores <pops.txt>.
```

## Examples

We provide examples of **lodestar**'s major use cases. The **lodestar** output files for the examples below can be found in the **examples/** directory of the git repo. They must be decompressed before use.

### Regions that Mirror Geography

We have all 99 FIN samples, 91 GBR samples, 107 IBS samples, and 107 TSI samples from the 1000 Genomes Project in EUR.vcf.gz. We obtained the centroids of the four countries in latitude and longitude and converted them to Cartesian coordinates. For each sample, we store the samples'  corresponding Cartesian position in EUR_target.tsv. The population labels are stored in EUR_labels.txt. 

We run **lodestar** in non-overlapping, 1000 loci windows.

```
lodestar -i EUR.vcf.gz -o EUR_geo -w 1000 -s 1000 --threads 4 --target EUR_target.tsv
```

The resulting files are **EUR_geo_windows.json** and **EUR_geo_summary.tsv**. 

We view the centered and normalized Cartesian coordinates from EUR_target.tsv that will be used in Procrustes analysis.

```
Rscript lodestarPlots.R targ 1 2 EUR_geo_windows.json EUR_labels.txt
```
![image](https://github.com/user-attachments/assets/6d430be2-97b8-45c4-9990-5bfcce9191e2)

We visualize the Procrustes statistic along the genome with the following command.

```
Rscript lodestarPlots.R tvals EUR_geo_windows.json
```
![image](https://github.com/user-attachments/assets/45fab13a-1472-4516-bbe6-30d657962c2f)

The window with the highest Procrustes statistic is located on Chromosome 15 and belongs to window 6236.

```
# sort -n -k 9 -r EUR_geo_summary.tsv | head -n 5
6236	25	chr15	27980202	28766518	1000	1000	9.781543	0.334417
5287	365	chr11	129570381	129865782	1000	1000	11.246692	0.297216
1889	124	chr4	38610560	38878328	1000	1000	14.742682	0.281424
7002	116	chr18	47398665	47777086	1000	1000	11.500504	0.270775
205	205	chr1	80635918	80932754	1000	1000	11.455091	0.269193
```

We plot the first two axes of the 6236'th window.

```
Rscript lodestarPlots.R mds 6236 1 2 EUR_geo_windows.json EUR_labels.txt 
```
![image](https://github.com/user-attachments/assets/7cd32298-6030-4522-9366-fde0429f0930)

### Regions that Preserve Population Stratification

By default **LODESTAR** performs Procrustes analysis against the genome-wide plot of relatedness. This identifies windows that preserve population stratification. Working off of the example above, we locate windows that preserve stratification between our group of European samples.

```
lodestar -i EUR.vcf.gz -o EUR -w 1000 -s 1000 --threads 4
```

The resulting files are **EUR_windows.json** and **EUR_summary.tsv**. 

We visualize the genome-wide relatedness plot.

```
Rscript lodestarPlots.R mds 0 1 2 EUR_windows.json EUR_labels.txt
```
![image](https://github.com/user-attachments/assets/dd53f34b-94e3-4869-bc7e-a04e4ce7ed8e)

We locate the window most similar to the genome-wide plot of relatedness.

```
# sort -n -k 9 -r EUR_summary.tsv | head -n 5
6236	25	chr15	27980202	28766518	1000	1000	9.781543	0.341530
953	360	chr2	135538481	136176553	1000	1000	16.999894	0.308006
951	358	chr2	134470079	134948720	1000	1000	14.859346	0.295844
6785	116	chr17	46117255	46241046	1000	1000	21.317265	0.290013
5287	365	chr11	129570381	129865782	1000	1000	11.246692	0.289944
```

The most similar local plot of relatedness to the genome-wide plot or relatedness is the 6236'th window. This is the same window as the above example, which is unsurprising since the genome-wide relatedness plot is similar to the Cartesian representation of the geographic relatedness of the samples. This is reflected in the Procrustes statistic between the genome-wide relatedness plot and the country centroids begin 0.911. Below we show the genome-wide relatedness plot Procrustes transformed onto the geographic relatedness plot.

```
Rscript lodestarPlots.R mds 0 1 2 EUR_geo_windows.json EUR_labels.txt
```
![image](https://github.com/user-attachments/assets/e0afe8ec-140c-43e0-a0dc-5139e51cacc2)


### Regions Lacking Structure

We have all markers on Chromosome 6 of the YRI individuals from the 1000 Genomes Project in YRI_chr6.vcf.gz. We run **lodestar** with windows of 1000 loci and a step size of 500 loci.

```
lodestar -i YRI_chr6.vcf.gz -o YRI_chr6 -w 1000 -s 500 --threads 2 --maf 0
```

The resulting **YRI_chr6_windows.json** file is used to create the plot below. We see a clear peak in sigma around the MHC-complex.

```
Rscript lodestarPlots.R sigma YRI_chr6_windows.json 
```
![image](https://github.com/user-attachments/assets/64a761be-0522-49ec-b901-0b5748282fe6)

### Inverted Segments

The 8 samples from the Standard (ST) and the 14 samples from the Arrowhead (AR) arrangements provided in Fuller et al. are in a VCF file AR_ST.vcf.gz. The two populations differ by one inverted segment. We run **lodestar** in non-overlapping, 100 loci windows without the Procrustes transform.

```
lodestar -i AR_ST.vcf.gz -o AR_ST -w 100 -s 100 --noTransform
```

The resulting file **AR_ST_windows.json** is used to create the plot below. We see clear separation between the two populations in the plot. Population labels are stored in **AR_ST_labels.txt**. We superimposed vertical black bars to indicate the inversion's breakpoints.

```
Rscript lodestarPlots.R axis 1 AR_ST_windows.json AR_ST_labels.txt 
``` 
![image](https://github.com/user-attachments/assets/af1eeb3b-0181-49fa-9f19-4c456fc80daa)

### Computing Global Only

In many cases, we may just be interested in the genome-wide relatedness plot. We disable windowing and only calculate the genome-wide relatedness plot with the **--global** option. We show how to calculate the global genome-wide relatedness plot with **lodestar** from the set of European samples, and then, we plot the MDS plot with the samples colored according to population. 
```
lodestar -i EUR.vcf.gz -o EUR_global --global --threads 4 --target EUR_target.tsv
Rscript lodestarPlots.R mds 0 1 2 EUR_global_windows.json EUR_labels.txt
```

### References

```
The 1000 Genomes Project Consortium. (2015). A global reference for human genetic variation. 
Nature. doi:https://doi.org/10.1038/nature15393

https://github.com/gavinr/world-countries-centroids

Fuller, Z. L., Haynes, G. D., Richards, S., and Schaeffer, S. W. (2017). Genomics of natural
populations: evolutionary forces that establish and maintain gene arrangements in drosophila
pseudoobscura. Molecular Ecology. doi:https://doi.org/10.1111/mec.14381
```

## Citation
