RNA Seq
=======

http://rseqc.sourceforge.net/#download
http://www.broadinstitute.org/cancer/cga/rnaseqc_run

I downloaded the GTF (transcripts file) from [ensembl](ftp://ftp.ensembl.org/pub/release-75//gtf/homo_sapiens/) using this command: 

    rsync  -av  rsync://ftp.ensembl.org/ensembl/pub/release-75/gtf/homo_sapiens/* .

I used this command to run RNA-SeQC

    java -jar /home/ionadmin/TRI_Scripts/RNA_Seq/RNA-SeQC_v1.1.8.jar -s "A_125|RNA_Barcode_None_001_rawlib.bam|First_try" -r $REF -o Analysis_Files -t /rawdata/software/GTF/Homo_sapiens.GRCh37.75.gtf 

But I got a bunch of errors saying that the transcripts and the reference fasta files are wrong...
