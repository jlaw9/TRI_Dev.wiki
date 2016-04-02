# Rare variant analysis of 25 candidate genes associated with attention-deficit hyperactivity disorder 
Matthew Durrant, Rahul K. Das, Anita Thapar, and Bonnie Rothberg

## Introduction
Attention-deficit/hyperactivity disorder (ADHD) is a common childhood disorder that is known to be highly heritable (1, Faraone 2005; 2, Stergiakouli 2010). Both common and rare genetic variants have been shown to play a role in the development of ADHD (3, Stergiakouli 2012), but very few SNPs have been shown to be significantly associated with the disorder. This suggests that ADHD should be understood in terms of genetic load as a highly polygenic disorder that is associated with multiple genetic risk factors (4, Hamshere 2013; 5, Martin 2015). The fact that little of the heritability of ADHD can so far be attributed to common variants suggests that other factors such as rare variants are likely contributing role in overall heritability of ADHD. The rare variants that have so far been implicated in the development of ADHD are typically large copy number variants (CNVs) spanning thousands of base pairs.

Analyzing candidate genes for rare variants associated with disease has been successfully performed previously in investigations of LDL cholesterol levels and the gene PCSK9 (6, Cohen 2005; 7, Cohen 2006). In this study, we analyze 25 candidate genes to identify missense mutations associated with this ADHD.
The Introduction should be succinct, with no subheadings, and should present the background information necessary to provide a biological context for the results.

## Materials and Methods

### Variant QC

### Performing a Gene Burden Analysis
The weighted statistic rank sum test (Madsen and Browning, 2009) is a gene burden test that I used to identify genes with \ a significant number of rare variants associated with the ADHD cohort. I executed this analysis using the VariantTools software suite (http://varianttools.sourceforge.net/). This software was developed initially in 2012. There may be alternative techniques to this one, but I found this software to be quite user-friendly. Another choice that we may want to consider is PLINK/SEQ.

#### VariantTools Installation
First, you need to correctly install VTools on your machine. Detailed instructions for installation can be found at http://varianttools.sourceforge.net/Main/Installation. I recommend installing the software as follows:
* Download the source file using `wget https://sourceforge.net/projects/varianttools/files/2.7.0/variant_tools-2.7.0-src.tar.gz`. There may be a new version available than this one.
* Unzip the file with `tar -xvzf variant_tools-2.7.0-src.tar.gz`
* `cd` to that unzipped folder
* Then type `sudo python3 setup.py install`

This should install VariantTools successfully. You can check to see if it is working by typing `vtools` on the command line. This is the command that is used to run the software.

#### Load Variants into VariantTools SQL Database
Next, I loaded all of my variants using the vtoo


First, I loaded the variants into a local database managed by VariantTools. There are instructions to install the software using pip, or installing it directly from source. If the pip installation doesn't work, I'd recommend performing a local installation and then adding its location to you path.

Once the software is installed, you need to add the variants to your software.

This test was performed using the VariantTools (v2.6.1) next-generation sequencing analysis toolkit and software application. Annotations were performed by the ANNOVAR annotate_variation.pl script (Version Date: 2014-07-14 03:13:01) using the hg19 reference genome. Results are shown in Table 1. Variants with greater than 10% missingness were removed from analyses.

P-values that meet a significance threshold of P= 0.05 / 26 genes = 0.0019 (As used by Madsen and Browning in their method paper) are highlighted in bold. The same test was employed using the Polyphen2 HDIV, Polyphen2 HVAR, and inverse SIFT scores as the weights rather than the rareness of a variant.
Final Quality Control Steps

Unique variants produced by our quality control pipeline were further filtered to produce our final variants that fell into our three observable classes: silent (S), missense (M), and disruptive (D). If more than 10% of genotypes were missing in either the cases or the controls, the variants were discarded. Only rare variants with an overall minor allele frequency of less than 1% were considered. This resulted in 661 total variants. 228 were discarded as UTR3, UTR5, upstream, ncRNA exonic, ncRNA exonic, non-frameshift deletions, non-frameshift insertions, and non-splice site intronic variants. 189 silent mutations, 234 missense mutations, and 10 disruptive mutations remained after all filtering.

## References
1. Faraone SV, Perlis RH, Doyle AE, Smoller JW, Goralnick JJ, Holm- gren MA, Sklar P: Molecular genetics of attention-deficit/hyper- activity disorder. Biol Psychiatry 2005; 57:1313–1323
2. Stergiakouli E, Thapar A: Fitting the pieces together: current research on the genetic basis of attention-deficit/hyperactiv- ity disorder (ADHD). Neuropsychiatr Dis Treat 2010; 6:551–560
3. Stergiakouli E, Hamshere M, Holmans P, Langley K, Zaharieva I, Hawi Z, et al. (2012): Investigating the contribution of common genetic variants to the risk and pathogenesis of ADHD. Am J Psychiatry 169: 186–194.  
4. Hamshere ML1, Langley K, Martin J, Agha SS, Stergiakouli E, Anney RJ, Buitelaar J, Faraone SV, Lesch KP, Neale BM, Franke B, Sonuga-Barke E, Asherson P, Merwood A, Kuntsi J, Medland SE, Ripke S, Steinhausen HC, Freitag C, Reif A, Renner TJ, Romanos M, Romanos J, Warnke A, Meyer J, Palmason H, Vasquez AA, Lambregts-Rommelse N, Roeyers H, Biederman J, Doyle AE, Hakonarson H, Rothenberger A, Banaschewski T, Oades RD, McGough JJ, Kent L, Williams N, Owen MJ, Holmans P, O'Donovan MC, Thapar A. Am J Psychiatry. 2013 Aug;170(8):909-16. doi: 10.1176/appi.ajp.2013.12081129. High loading of polygenic risk for ADHD in children with comorbid aggression. 
5. Martin J, Hamshere ML, Stergiakouli E, O'Donovan MC, Thapar A. Biol Psychiatry. 2014 Oct 15;76(8):664-71. doi: 10.1016/j.biopsych.2014.02.013. Epub 2014 Feb 25. Genetic risk for attention-deficit/hyperactivity disorder contributes to neurodevelopmental traits in the general population. 
6. Cohen J, et al. (2005) Low LDL cholesterol in individuals of African descent resulting from frequent nonsense mutations in PCSK9. Nat Genet 37(2):161–165.
7. Cohen JC, Boerwinkle E, Mosley TH, Jr., Hobbs HH (2006) Sequence variations in PCSK9, low LDL, and protection against coronary heart disease. N Engl J Med 354(12):1264–1272.