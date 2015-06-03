TRI Data Management
==================

Jeff Law – jlaw@childhooddiseases.org

01/09/2014

## Goal
Free up space on TRI servers by deleting the individual runs
of samples for which the merged bam file has 1) completed variant
calling and 2) passed the coverage cutoffs.

## Overview 
Once a sample has been sequenced, QC’d and merged, we
usually have at least three copies of the sequencing data BAM files
located on a couple of servers. Here are the locations:

1. Runs are located on the proton on PGM where they were sequenced.
    These can be deleted from the browser (see Step 2).

1. Runs are located on the analysis server (either Triton or Lam) we
    use to analyze the data. These can be deleted from the terminal. I’m
    current working incorporating their deletion into the plugin to
    automate everything, but for now, I am writing bash scripts to
    delete them.

1. The reads from each run of a sample are found within the merged bam.

Once the runs are merged into a high quality merged.bam file, we can
delete the two copies of the individual bam files. If a sample has only
one run, then there is no merged bam file.

With the amount of sequencing performed at TRI, we can fill up 40
Terabytes worth of storage space rather quickly if we’re not careful.
The more redundant data we can remove, the better (with some
exceptions).

### Gather the List of Complete Samples

***Step 1***: Gather the list of complete samples meaning samples for
which the merged bam file has 1) completed variant calling and 2) passed
the coverage cutoffs.

I have done this for Einstein and I’m assuming I’ll be the one who will
do this for other projects as well.

***\
***

### Delete Runs from the Browser

Delete the individual runs of a completed sample from the proton or
PGM’s web browser.

***Step 1***: Open a web browser (I use Chrome, Firefox and Safari) and
type in the IP address of the proton or PGM you wish to manage the data
for and enter your username and password. See <span id="AppendixI"
class="anchor"></span>Appendix I for a list of IP addresses.

![](media/dm1.png)

![](media/dm2.png)

***Step 2***:** Navigate to the “Data” tab and then
the “Data Management” tab.

***Step 3***: Delete the “Output” data or bam file of the runs of a
sample.

![](media/dm3.png)

Scroll down to the bottom and search for the run ID
or sample name of the sample for which you wish to delete the runs. You
will most likely see two reports for each run, one being the actual
data, and the other being the thumbnail. We are not interested in
deleting the thumbnail (\_tn) of a run because of how small it is. You
should be able to see if a run has been archived or deleted in the
“Output” column. Click on the cog wheel at the far right of a run for
data management options.

***Step 3***: Delete the output files of a run.

First double-check you’re deleting the correct run. Then select the
“Output Files,” click on “Delete Selected, ” and then “Confirm”

![](media/dm4.png)

***Step 4***: You should see that the output files for the run you
selected marked as “Deleted” after 5-10 seconds.

![](media/dm5.png)

### Delete Runs from the Analysis Server

I wrote a quick bash script *[cleanup_sample.sh]()* that will delete the bam file of failed runs and/or individual runs of a merged file.

**Use with caution!**

I suggest opening the cleanup script in vim and commenting out all of the ```rm -r```.
Then run the script to see which files will be deleted.
After you have ensured you are deleting only the correct data, you can uncomment the ```rm -r``` command.

Here are the two vim commands you can use:

```vim
# to comment:
:%s/rm -r/#rm -r/g

# to uncomment:
:%s/#rm -r/rm -r/g
```
