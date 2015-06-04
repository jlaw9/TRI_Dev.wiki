Ion Reporter
============

### Uploading Bam Files to Ion Reporter for Analysis

1. Log into the IR server over a web browser
     1. type the IP address of the server into the browser
          * If you are not at TRI and don't have VPN access to the TRI network, you won't be able to access TRI servers.
     1. Log In
1. Upload the samples to the analysis server using either 
     * the web interface 
     * [Ion Reporter Command Line Uploader](https://192.168.200.183/ionreporter/help/index.html#importData-standAlone) (CLU)
          * Download the CLU by clicking on the settings cog wheel in the top right of the IR webpage. 
          * Follow the instructions in the README to add it to your path and such.
          * Example call: 
               
                    irucli.sh --serverAddress 192.168.200.183 --sn ZP_Tumor_Merged_03072015 --sp ZP_Tumor_Merged_03072015.bam --sg male --IRVersion IR44 --userName jlaw@childhooddiseases.org

               * supposedly the --authToken option allows you to not have to type in a password, but the Token I got from the settings cog wheel in the top right of the IR webpage did not work for me... not sure why
          * You can also create a CSV and use it to push all of your samples. You only need to enter the passowrd once! You need the following files:
               * [irconfig.properties](https://github.com/jlaw9/TRI_Dev/wiki/media/irconfig.properties) 
               * A CSV containing: sample_name,path/to/bam,gender. (example: [SEGA_runs_example.csv](https://github.com/jlaw9/TRI_Dev/wiki/media/SEGA_runs_example.csv))

                    irucli.sh -s /absolute/path/to/csvfile.csv -c irconfig.properties

          * You should see your uploaded sample in the "Samples" tab of IR once they are done uploading

      > Careful when uploading merged bam files. Analyses that require TMAP (such as a Tumor/Normal pair analysis) will fail because the headers of the merged bam file are different. What you have to do for those cases is upload each run's bam file individually, and then define them all as the same sample.


### Run the Tumor/Normal Comparison analysis

1. Click on the "Analyses" tab -> Launch
2. I ran the "AmpliSeq Exome tumor-normal pair" v4.4
3. select the tumor/normal samples. Make sure the tumor bam is in the "Tumor" square and same for normal
4. Click next
5. Launch
6. You're don!
