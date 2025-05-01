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

We provide examples of **lodestar**'s major use cases. We provide two example VCF files: **EUR_40_chr6.vcf.gz** and inv.vcf.gz. Both are found in the **examples/** directory of the git repo. **EUR_40_chr6.vcf.gz** contains the first 40MB on Chromosome 6 for 10 samples from the FIN, GBR, IBS, and TSI populations respectively. It is accompanied by **EUR_40_labels.txt**, which associates each sample with their respective population, and **EUR_40_target.tsv**, which associates each sample with the centroid of their country of origin in Cartesian coordinates. The script **create_eur.sh** was used to create the three files. The file **AR_ST.vcf.gz** contains a subset of Chromosome 3 from two populations AR and ST from Fuller et al. The two populations differ by one inverted segment. 

### Regions that Mirror Geography

We run **lodestar** in 100 loci windows with a 50 loci step stize.

```
lodestar -i EUR_40_chr6.vcf.gz -o EUR_40_geo -w 100 -s 50 --threads 2 --target EUR_40_target.tsv
```

The resulting files are **EUR_40_geo_windows.json** and **EUR_40_geo_summary.tsv**. 

We view the centered and normalized Cartesian coordinates from EUR_40_target.tsv that will be used in Procrustes analysis.

```
Rscript lodestarPlots.R targ 1 2 EUR_40_geo_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/fca94b8b-4fe3-49ad-8650-48b531085ca1)

We visualize the Procrustes statistic along the segment with the following command.

```
Rscript lodestarPlots.R tvals EUR_40_geo_windows.json
```
![image](https://github.com/user-attachments/assets/31920ca2-8c1e-471b-b907-e75d59a67a03)

The window with the highest Procrustes statistic is located on Chromosome 15 and belongs to window 6236.

```
# sort -n -k 9 -r EUR_40_geo_summary.tsv | head -n 5
349	349	chr6	5148477	        5171271	        100	100	4.515103	0.501472
348	348	chr6	5139888	        5156689	        100	100	4.272556	0.469360
953	953	chr6	14138948	14164974	100	100	4.929484	0.463763
957	957	chr6	14209876	14256907	100	100	5.337761	0.458336
820	820	chr6	11895729	11914405	100	100	4.414318	0.455818
```

We plot the first two axes of the 349'th window.

```
Rscript lodestarPlots.R mds 6236 1 2 EUR_geo_windows.json EUR_labels.txt 
```
![image](https://github.com/user-attachments/assets/925ed051-0dff-4e74-a2cd-36e95d11435f)

### Regions that Preserve Population Stratification

By default **LODESTAR** performs Procrustes analysis against the genome-wide plot of relatedness. This identifies windows that preserve population stratification. Working off of the example above, we locate windows that preserve stratification between our group of European samples.

```
lodestar -i EUR_40_chr6.vcf.gz -o EUR_40 -w 100 -s 50 --threads 2
```

The resulting files are **EUR_40_windows.json** and **EUR_40_summary.tsv**. 

We visualize the genome-wide relatedness plot.

```
Rscript lodestarPlots.R mds 0 1 2 EUR_40_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/072cfe82-6a52-4e0d-8ceb-ea3bc516574d)

We locate the window most similar to the genome-wide plot of relatedness.

```
# sort -n -k 9 -r EUR_40_summary.tsv | head -n 5
2534	2534	chr6	32586015	32589375	100	100	4.642266	0.822563
2526	2526	chr6	32574935	32577515	100	100	4.830272	0.809584
2535	2535	chr6	32588114	32591287	100	100	4.662809	0.807939
2512	2512	chr6	32549902	32550937	100	100	5.976544	0.806353
2496	2496	chr6	32533757	32535042	100	100	5.616267	0.805768
```

### Regions Lacking Structure

Regions that lack structure are reflected in a high sigma value. We change our window sizes to something more realistic.

```
lodestar -i EUR_40_chr6.vcf.gz -o EUR_40 -w 1000 -s 1000 --threads 2
```

We graph sigma along the segment.

```
Rscript lodestarPlots.R sigma EUR_40_windows.json
```
![image](https://github.com/user-attachments/assets/e314fac5-6a56-4829-95b1-2b11ce31b361)

We print the highest sigma values.

```
# sort -n -k 8 -r EUR_40_summary.tsv | head -n 5
134	134	chr6	32718907	32744889	1000	1000	20.351767	0.284114
132	132	chr6	32669003	32692598	1000	1000	19.511704	0.413473
115	115	chr6	31313193	31339750	1000	1000	19.446417	0.308889
79	79	chr6	23678946	23865595	1000	1000	19.352739	0.339063
128	128	chr6	32593801	32612056	1000	1000	19.172659	0.727174
```

We see the regions that lack structure are in the MHC-complex. We plot the window with the most variation.

```
Rscript lodestarPlots.R mds 134 1 2 EUR_40_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/b2bf9a63-3db9-4cc4-9b09-31fed6cb65a1)

### Inverted Segments

We run lodestar in non-overlapping, 100 loci windows without the Procrustes transform. Setting MAF to 0, we only exclude monomorphic sites.

```
lodestar -i AR_ST.vcf.gz -o AR_ST -w 100 -s 100 --noTransform --maf 0
```

We see separation between the two populations in the plot; however, the inferred differentiation extends beyond the boundaries of the inversion breakpoints. Population labels are stored in AR_ST_labels.txt. We superimpose the breakpoints of the inverted segment in the plot.

```
Rscript lodestarPlots.R axis 1 AR_ST_windows.json AR_ST_labels.txt 
``` 
![image](https://github.com/user-attachments/assets/3a6ffc09-3f62-4e73-905e-585f885b96b3)

### Computing Global Only

In many cases, we may just be interested in the genome-wide relatedness plot. We disable windowing and only calculate the genome-wide relatedness plot with the **--global** option. We show how to calculate the global genome-wide relatedness plot with **lodestar** from the set of European samples, and then, we plot the MDS plot with the samples colored according to population. 
```
lodestar -i EUR_40.vcf.gz -o EUR_global --global --threads 2 --target EUR_40_target.tsv
Rscript lodestarPlots.R mds 0 1 2 EUR_global_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/4ccafb34-0e39-46ce-a710-2a3896df28fd)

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
