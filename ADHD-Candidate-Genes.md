# Rare variant analysis of 25 candidate genes associated with attention-deficit hyperactivity disorder 
Matthew Durrant, Rahul K. Das, Anita Thapar, and Bonnie Rothberg

## Introduction
Attention-deficit/hyperactivity disorder (ADHD) is a common childhood disorder that is known to be highly heritable (1, Faraone 2005; 2, Stergiakouli 2010). Both common and rare genetic variants have been shown to play a role in the development of ADHD (3, Stergiakouli 2012), but very few SNPs have been shown to be significantly associated with the disorder. This suggests that ADHD should be understood in terms of genetic load as a highly polygenic disorder that is associated with multiple genetic risk factors (4, Hamshere 2013; 5, Martin 2015). The fact that little of the heritability of ADHD can so far be attributed to common variants suggests that other factors such as rare variants are likely contributing role in overall heritability of ADHD. The rare variants that have so far been implicated in the development of ADHD are typically large copy number variants (CNVs) spanning thousands of base pairs.

Analyzing candidate genes for rare variants associated with disease has been successfully performed previously in investigations of LDL cholesterol levels and the gene PCSK9 (6, Cohen 2005; 7, Cohen 2006). In this study, we analyze 25 candidate genes to identify missense mutations associated with this ADHD.
The Introduction should be succinct, with no subheadings, and should present the background information necessary to provide a biological context for the results.

## Materials and Methods

### Variant QC

### Performing a Gene Burden Analysis
The weighted statistic rank sum test (Madsen and Browning, 2009) is a gene burden test that I used to identify genes with \ a significant number of rare variants associated with the ADHD cohort. I executed this analysis using the Variant Tools software suite (http://varianttools.sourceforge.net/). This software was developed initially in 2012. There may be alternative techniques to this one, but I found this software to be quite user-friendly. Another choice that we may want to consider is PLINK/SEQ.

#### Variant Tools Installation
First, you need to correctly install VTools on your machine. Detailed instructions for installation can be found at http://varianttools.sourceforge.net/Main/Installation. I recommend installing the software as follows:
* Download the source file using `wget https://sourceforge.net/projects/varianttools/files/2.7.0/variant_tools-2.7.0-src.tar.gz`. There may be a new version available than this one.
* Unzip the file with `tar -xvzf variant_tools-2.7.0-src.tar.gz`
* `cd` to that unzipped folder
* Then type `sudo python3 setup.py install`

This should install Variant Tools successfully. You can check to see if it is working by typing `vtools` on the command line. This is the command that is used to run the software.

#### Load variants into project
Once the software is installed, you need to add the variants to a locally managed SQLite database. This is one of the features I like most about Variant Tools, once you add the VCF files to the local database you know longer have to worry about managing those files separately from the database. Instructions for loading the variants into the local database can be found at http://varianttools.sourceforge.net/Vtools/Import. A brief summary is included here.

Make sure that the variants that you have discovered are in VCF file format. VariantManager, the software I wrote for Germline Variant QC, is able to generate these VCF files using the `--output` option. Make sure that these VCF files are all in their own folder. You can then load them into the database as follows:
* Initiate a new project in the current directory by executing `vtools init <PROJECT_NAME>`. This will create a local project that is to be stored in the directory in which you executed the command. You must be in this directory when executing vtools in order to interact with this project.
* Execute `vtools show formats`. If not already updated, this will load some important data such as the hg19 database. It will then show you the variant file formats that can be used for the project.
* Load the variants into the project by executing `vtools import vcfs/* --build hg19` where `vcfs/` is the folder that contains all of your VCF files.
* In order to load the phenotypes of the samples into the database, see the following website: http://varianttools.sourceforge.net/Vtools/Phenotype

If all the variants have been loaded, then continue on to variant annotation.

#### Load variant annotations
You can now perform annotations of the variants and load them into your database, all using the Variant Tools software. Detailed information about this process can be found at http://varianttools.sourceforge.net/Annotation/HomePage. A brief summary is included here:
* Look at all of the possible annotation databases using `vtools show annotations`.
* For this project, we are primarily interested in databases that offer predictions of deleteriousness for each of our genetic variants. 
* We can annotate our variants with this information using `vtools use dbNSFP`.
* This will download the database and annotate the variants according to predicted deleteriousness. It will provide information such as SIFT scores, polyphen scores, MutationTaster scores, etc. It's quite a large file, so make sure there is enough space on your hard drive.
* You can then annotate the variants for their mutation type, whether they be silent, nonsynonymous, or disruptive mutations. Variant Tools does this using ANNOVAR installed on your machine. You can easily perform this annotation using the command `vtools execute ANNOVAR  geneanno --annovar_path path/to/my/annovar`. More information about this is available at http://varianttools.sourceforge.net/Pipeline/Annovar.

If you do not want to download the entire dbNSFP database, you can perform your own annotation of a VCF file using ANNOVAR to produce the deleterious, and then you can load that file into the project. Details for completing this can be found at http://varianttools.sourceforge.net/Annotation/New.

You can check to make sure that your annotaitons have worked using the command `vtools show fields`. Check to make sure that the fields you want are available. You can quickly view some of the annotations using `vtools output variant chr pos ref alt mut_type region_name -l 20`. You can specify additional annotation fields of interest.

MORE INFO HERE

#### Create variant subsets
A group of variants is called a table. You can see the tables available in your project using the command `vtools show tables`. If you have been following this walkthrough exactly, then you will see only one table called `variant`, which is the master variant table. For this project, we want to look only at rare variants, or variants that occur at less than a 1% frequency. We also need to perform some further QC on the variants. Information for subsetting the variants in this way can be found at http://varianttools.sourceforge.net/Vtools/Update. The steps that needed to be taken are outlined as follows:
* Generate the necessary statistics by executing the command `vtools update variant --from_stat 'total=#(GT)' 'num=#(alt)' 'hom=#(hom)' 'het=#(het)' 'missing=#(missing)'`
* We can now work with these specific statistics. View some of them be executing `vtools output variant chr pos ref alt total missing -l 20`
* Calculate the missingness percentage with the command `vtools update variant --set 'missingness=missing/(total+missing*1.0)'`

Actually selecting a subset of variants and creating a new table is performed with the `select` option in vtools. Details about the `select` option can be found at http://varianttools.sourceforge.net/Vtools/Select. You can select the variants that are missing less than 10% of genotypes with the following commands:
* `vtools select variant 'missingness < 0.1' -t missing_filtered 'variants with missingness less than 10%'
* Check to make sure the new table exists using the `vtools show tables` command.

We now want to filter our new variant table to only those variants with a allele frequency of less than 1% among all samples. We can create this metric as follows:
* `vtools update missing_filtered --set "maf=maf()"`
* Check the new field with `vtools output missing_filtered chr pos maf`
* `vtools select missing_filtered 'maf < 0.01' -t rare_variants 'variants with maf less than 1%'`
* Check that the table was properly created using the command `vtools show tables`

Let's filter the dataset one step closer to our final data set. We want to filter them to only those that occur in exonic regions within genes as nonsynonymous variants. This is done using the following commands:
* `vtools select rare_variants "mut_type = 'nonsynonymous SNV' OR mut_type='stopgain' or mut_type='stoploss' OR mut_type='frameshift deletion' OR mut_type='frameshift insertion'" -t rare_nonsyn_vars 'All rare, nonsynonymous mutations'`
* Check that your table was created properly with `vtools show tables`.

NOW FILTER BY AVAILABLE MUTATION PREDICTION INFORMATION

#### Perform genetic burden analysis
Specific details regarding genetic association analyses are available at the website http://varianttools.sourceforge.net/Association/HomePage. First, we will perform a Weighted Sum Statistic via Rank Test, which was published by Madsen and Browning in 2009 (http://varianttools.sourceforge.net/Association/WSS). This test weights each of the variants by their minor allele frequency, and then considers variants in aggregate to assign a statistic to each individual gene. We will implement this test as follows:
* Check out the details of the test with the command `vtools show test WSSRankTest`.
* You can perform this analysis with the following command:
    * `vtools associate rare_nonsyn_vars aff -m "WSSRankTest --name wss -p 5000" --group_by region_name --to_db wss -j8 > wss.txt` where rare_nonsyn_vars is the name of the table being usedd, and aff is the name of the phenotype column of interest. `-p 5000` indicates that there will be 5000 permutations performed on the data.

variant_region_name     sample_size_wss num_variants_wss        total_mac_wss   statistic_wss   pvalue_wss 
 
ITGA3                   1232            10                      41              43006           0.00079984  

HMGA2                   1232            3                       8               10596           0.0113977   

FBLN2                   1232            20                      69              47736           0.019996    

CACNA1C                 1232            16                      42              39549           0.0327934   

NDE1                    1232            4                       11              13039           0.0463907   

ADORA3                  1230            3                       9               10565           0.109723    

MYH11                   1232            26                      62              51286           0.172827    

WDR11                   1232            9                       16              14260           0.250749    

SORL1                   1232            35                      74              58337           0.288711    

SLC6A2                  1232            7                       30              22579           0.664336    

KIAA0430                1232            16                      73              51877           0.847153    

ABCC1                   1232            30                      58              38260           0.886114    

TRPM3                   1232            17                      51              34442           0.899101    

TSC1                    1232            14                      36              20170           0.994006    

SYNGAP1                 1232            5                       6               6935            0.163836    

PCBD1                   1232            4                       5               5706            0.356643    

SGPL1                   1230            4                       6               5696            0.361638    

FOPNL                   1232            3                       5               4480            0.446553    

GRIN2B                  1232            6                       7               6930            0.509491    

GALNT2                  1232            4                       12              9360            0.639361    

COMT                    1232            2                       3               2022            0.64036     

TNFSF8                  1232            4                       5               3251            0.798202    

SHANK3                  1232            6                       7               4480            0.845155    

WNT5B                   1232            4                       4               2022            0.928072    
 
## References
1. Faraone SV, Perlis RH, Doyle AE, Smoller JW, Goralnick JJ, Holm- gren MA, Sklar P: Molecular genetics of attention-deficit/hyper- activity disorder. Biol Psychiatry 2005; 57:1313–1323
2. Stergiakouli E, Thapar A: Fitting the pieces together: current research on the genetic basis of attention-deficit/hyperactiv- ity disorder (ADHD). Neuropsychiatr Dis Treat 2010; 6:551–560
3. Stergiakouli E, Hamshere M, Holmans P, Langley K, Zaharieva I, Hawi Z, et al. (2012): Investigating the contribution of common genetic variants to the risk and pathogenesis of ADHD. Am J Psychiatry 169: 186–194.  
4. Hamshere ML1, Langley K, Martin J, Agha SS, Stergiakouli E, Anney RJ, Buitelaar J, Faraone SV, Lesch KP, Neale BM, Franke B, Sonuga-Barke E, Asherson P, Merwood A, Kuntsi J, Medland SE, Ripke S, Steinhausen HC, Freitag C, Reif A, Renner TJ, Romanos M, Romanos J, Warnke A, Meyer J, Palmason H, Vasquez AA, Lambregts-Rommelse N, Roeyers H, Biederman J, Doyle AE, Hakonarson H, Rothenberger A, Banaschewski T, Oades RD, McGough JJ, Kent L, Williams N, Owen MJ, Holmans P, O'Donovan MC, Thapar A. Am J Psychiatry. 2013 Aug;170(8):909-16. doi: 10.1176/appi.ajp.2013.12081129. High loading of polygenic risk for ADHD in children with comorbid aggression. 
5. Martin J, Hamshere ML, Stergiakouli E, O'Donovan MC, Thapar A. Biol Psychiatry. 2014 Oct 15;76(8):664-71. doi: 10.1016/j.biopsych.2014.02.013. Epub 2014 Feb 25. Genetic risk for attention-deficit/hyperactivity disorder contributes to neurodevelopmental traits in the general population. 
6. Cohen J, et al. (2005) Low LDL cholesterol in individuals of African descent resulting from frequent nonsense mutations in PCSK9. Nat Genet 37(2):161–165.
7. Cohen JC, Boerwinkle E, Mosley TH, Jr., Hobbs HH (2006) Sequence variations in PCSK9, low LDL, and protection against coronary heart disease. N Engl J Med 354(12):1264–1272.