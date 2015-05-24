Adding a new Project
====================

1. Upload the bed file to the TS browser Data->Projects->"Create a New Project". The merged and unmerged versions of the bed file should be created automagically after you upload the file. They can be found at:

		/results/uploads/BED/##/Your_uploaded_file.bed 
		/results/uploads/BED/##/hg19/merged/detail/Your_uploaded_file.bed 
		/results/uploads/BED/##/hg19/unmerged/detail/Your_uploaded_file.bed 

	The ## is probably the biggest number as it appears to increment with each new project.

1. scp those files to your analysis server (you'll have to rename the merged and unmerged files)

	1. The file convention we've used is /results/support_files/BED/project/files.bed
	1. With the TS 4.4 update, the partitioning will change, so either we create a symbolic link to "/results/support_files/BED" or just change our file convention

1. Create the +-10 bed files used to get the "+10 % amplicon coverage" and "bp-10 % 30x amplicon coverage" using the script [getAmpliconLoci.pl](https://github.com/jlaw9/TRI_Dev/blob/master/New_Project/getAmpliconLoci.pl).

		$ ~/TRI_Dev/New_Project/getAmpliconLoci.pl  WG_IAD71798.20150311.designed.bed  10  0 > K08_startLoci.bed 
		$ ~/TRI_Dev/New_Project/getAmpliconLoci.pl  WG_IAD71798.20150311.designed.bed  10  1 > K08_endLoci.bed 

1. Setup the project JSON file with the correct paths, JSON files, etc. 
