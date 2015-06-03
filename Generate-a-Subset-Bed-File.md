Generate A Subset Bed File
==========================

Often we will want to generate a subset bed file to zoom in on specific genes in an analysis.

Here are the steps Ozlem used to create the 718 subset gene list for PNET.


## Ozlem's Steps
Combined gene list from Broad, Ion CCP, Foundation Medicine and Memorial Sloan; 



Individual files used to create the above matrix (note that HUGO synonyms were taken into account while creating the spreadsheet above, so original gene list may show a few differences. These differences MUST have been captured in the last column of the spreadsheet: "Alternate Symbols used in panels")

Ion CCP: 

Broad: 

Foundation Medicine:    note that Foundation Medicine gene list has 2 replicates (gene 
IL7R and KAT6A)


Memorial: 


Step 1: Uploaded the 718 gene list to UCSC table browser by pasting the "chr  start_pos  end_pos" of each gene in the "defined regions" option of the **region** section

Step 2: Selected “whole gene” from BED output.  Generated BED file capturing all transcripts for the 718 genes. Copied BED file to Triton: 

/rawdata/support_files/BED/718_ucsc_wholeGene.bed

Step 3: Using bedtools, intersected AmpliseqExome bed file with Step 2 output (check below path on Triton) 

bedtools intersect -a AmpliSeqExome.20131001.designed.bed -b 718_ucsc_wholeGene.bed -u > AmpliSeqExome_PNET_subset.bed 



/rawdata/support_files/BED/



Above BED file is capturing all 718 genes, if we were to subset out only the 7 genes from Vogelstein paper from Ampliseq Exome BED file (see paper below):   

PASS/FAIL status for runs (before discussion with Bonnie):      

PASS/FAIL status for runs (after discussion with Bonnie):    

The major changes in the final spreadsheet are;  (i) exclude Neptune runs by default (ii) increase % expected median read length to 85% 
This final spreadsheet is used as basis to determine which runs to include/exclude in merge process 



QC on merged data is available at (Triton): /mnt/Despina/projects/PNET_merged

QC before merge is available at (Triton): /mnt/Despina/projects/PNET

To generate 3x3 tables corresponding to 718 genes I used the following scripts: /results/ozlem/pnet_merge_analysis/QC_subset.sh
                                                                      /results/ozlem/pnet_merge_analysis/QC_subset_chr1.sh


Just noticed that there are duplicate entries after I ran QC_subset.sh and generated somatic.csv/somatic.vcf You will need to correct this 
example: /results/ozlem/pnet_merge_analysis/263/allChr/matched_variants_intersect_snp_indel.csv 
/results/ozlem/pnet_merge_analysis/263/allChr/annovar_out/somatic.vcf


Something wrong with WT-WT base count in sample 146, much lower than what it should be: /mnt/Despina/projects/PNET_merged/146/QC

run_info_json file for merged normal and tumor does not have median read length. Include this metric to be calculated on merged BAM file so that we can tabulate. You should be able to use "ionstats alignment" or "ionstats basecaller" 



Vogelstein paper from which Bonnie wants to subset out the 7 genes: 
