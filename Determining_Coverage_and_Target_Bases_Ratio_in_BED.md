Determining Covered and Target Bases Ratio in Design BED file
=============================================================

Özlem Yilmaz – 08/25/14 – oyilmaz@childhooddiseases.org

##Goal
In an ideal scenario, a single Amplicon in design BED file
will cover an exon. However, in some instances multiple Amplicons need
to be defined to cover the coding region of the exon. In these cases,
one needs to account for the bases falling outside of the coding region
since these bases will not be the target for germline/somatic variant
detection. Also, the number of covered bases may not be identical to the
target bases so one can determine the ratio of the two metrics.

![](media/dctb1.png)

***Step 1:*** Download “refFlat.txt.gz” file from UCSC site;
<http://hgdownload.soe.ucsc.edu/goldenPath/hg19/database/>

The file is in compressed format, and it should be de-compressed (if you
are on a MAC, the file will automatically be de-compressed once you
double-click on it).

The format of the refFlat.txt file is as follows; gene name, transcript
name, chr name, strand orientation, transcription start position,
transcript end position, coding region start position, coding region end
position, no of exons, exon start position, exon end position.

***Step 2:*** Go to UCSC Table Browser to generate BED file capturing
start and end position of each coding exon;
<http://genome.ucsc.edu/cgi-bin/hgTables?command=start>

![](media/dctb2.png)

Please note that although build 38 is available for human genome
assembly, version 37 was selected above to match our aligned BAM files.

***Step 3:*** Click “get output” in Step 3 (after making the appropriate
selections). Once the page refreshes, select “Coding exons”.

![](media/dctb3.png)

***Step 4:*** Once the page re-loads, copy the output to a local file
created in a simple text editor.

![](media/dctb4.png)

***Step 5:*** Create subset BED file capturing single transcript from
CDS BED file

> *readRefFlatCDS.pl Ref\_FLAT.txt\_fromStep2 CDS\_BED\_fromStep4 \>
> CDSonlyOutput.BED*

***Step 6:*** Sort the output BED file from Step 5 using *bedtools*.

> *bedtools sort –i CDSonlyOutput.BED \> CDSonlyOutput\_Sorted.BED*

***Step 7:*** Count the \# of bases in output from Step 6

> *countCDSbase.pl CDSonlyOutput\_Sorted.BED*

The total no of bases captured in intervals of CDS regions will be
printed out to the screen; **33344507**

***Step 8:*** Find the difference between any design BED file and CDS
regions covered (output from Step 6);

> *bedtools subtract –a Design\_BED file –b CDSonlyOutput\_Sorted.BED \>
> output.BED*

***Step 9:*** Count the \# of bases in output BED file from Step 9

> *countCDSbase.pl output.BED*

For instance, using Radiogenomics design BED file, one would get;
**143667** bases after bedtools subtract

***Step 10:*** Merge the input BED file from Step 9 to count the bases
in the original design BED file

> *bedtools merge –i Design\_BED file \> Design\_BED file\_merged*
>
> *countCDSbase.pl Design\_BED file\_merged*

For instance, using Radiogenomics design BED file, one would get;
**507999** bases in original design BED file

***Step 11:*** Find the ratio of covered bases to target bases;

The difference among the counts obtained from Step 10 and 9 will yield
the covered bases. For Radiogenomics project, covered bases will be
equal to 507999-143667= 364332

One can then obtain the ratio of covered bases to target bases (Step 7
output): 364332/33344507 = 0.011

