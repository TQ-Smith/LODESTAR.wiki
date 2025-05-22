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
![image](https://github.com/user-attachments/assets/2fc34316-1ad8-4f7a-80a3-f8e2195f2325)

We visualize the Procrustes statistic along the segment with the following command.

```
Rscript lodestarPlots.R tvals EUR_40_geo_windows.json
```
![image](https://github.com/user-attachments/assets/e5ce0bbe-fb92-429d-9eb0-4d7e7043e370)

The window with the highest Procrustes statistic is the 338'th window.

```
# sort -n -k 9 -r EUR_40_geo_summary.tsv | head -n 5
338	338	chr6	5143958	        5160652	        100	100	4.344203	0.477052
2644	2644	chr6	33070367	33077781	100	100	6.126496	0.457799
792	792	chr6	11896231	11916256	100	100	4.390031	0.455728
2645	2645	chr6	33071990	33081144	100	100	5.335624	0.454846
924	924	chr6	14209614	14261327	100	100	5.463414	0.453712
```

We plot the first two axes of the 349'th window.

```
Rscript lodestarPlots.R mds 338 1 2 EUR_40_geo_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/7803cbe6-c907-4f4e-b43a-7e08c02d5ca2)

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
![image](https://github.com/user-attachments/assets/39824a71-b8a8-49f9-9b52-7f8fc75f4de8)

We locate the window most similar to the genome-wide plot of relatedness.

```
# sort -n -k 9 -r EUR_40_summary.tsv | head -n 5
2440	2440	chr6	32585916	32589283	100	100	4.622124	0.813910
2441	2441	chr6	32588047	32591230	100	100	4.556598	0.810852
2432	2432	chr6	32574724	32576979	100	100	5.062935	0.810366
2418	2418	chr6	32549760	32550726	100	100	5.870483	0.803557
2403	2403	chr6	32533771	32535158	100	100	5.618021	0.799987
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
![image](https://github.com/user-attachments/assets/a28c0d54-24b4-40be-b6c9-5cefb0387b23)

We print the highest sigma values.

```
# sort -n -k 8 -r EUR_40_summary.tsv | head -n 5
129	129	chr6	32714422	32739931	1000	1000	20.137545	0.284249
111	111	chr6	31323985	31345185	1000	1000	19.835174	0.397637
76	76	chr6	23674220	23863259	1000	1000	19.399148	0.332435
127	127	chr6	32666705	32688947	1000	1000	19.113994	0.460472
123	123	chr6	32588047	32607301	1000	1000	18.475815	0.761688
```

We see the regions that lack structure are in the MHC-complex. We plot the window with the most variation.

```
Rscript lodestarPlots.R mds 129 1 2 EUR_40_windows.json EUR_40_labels.txt
```
![image](https://github.com/user-attachments/assets/7c0ae905-175b-4fa1-86b1-c8a2a3933df5)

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
