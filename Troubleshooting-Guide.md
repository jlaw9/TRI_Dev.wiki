Proton / PGM Troubleshooting Guide
========================

This guide is an attempt to document the problems we ran into on the PGM and the steps we used to fix them. 
The hope is that if the problem repeats itself, we can easily fix the problem the second time.

If you can't find a solution to your problem here, Ion Torrent has a [troubleshooting guide](http://mendel.iontorrent.com/ion-docs/Troubleshooting_5603767.html) which has been super helpful! Scroll down to the bottom and you'll see a bunch of other topics listed. 

Also, for bioinformatics support from Ion Torrent, send an email to [ngs-amsupport@lifetech.com](mailto:ngs-amsupport@lifetech.com). Yang is usually the one who helps us. If Yang or someone at Ion is unable to help us, Bernard Puc [bernard.puc@lifetech.com](mailto:bernard.puc@lifetech.com) is also familiar with our situation at TRI and Yale and is very helpful.

## Troubleshooting a loss of connection between the PGM and the Proton

1. Ensure the two are on the same software version.

1. Try rebooting the TS server

1. If the PGM is giving the following errors:
	- "No connectivity to Torrent server"
	- "No connectivity to FTP server"
	- "Cannot connect to FTP server due to invalid ip address"

	Bernard said: "I logged into the server and found that webserver, gridengine, celeryd services were not running. 
	Started them up.  Not sure why they would not start with a reboot.  Who is your field service contact?
	The dhcp service was also not running on the Torrent Server, and the PGM did not get assigned an IP address as a result."

	Below is the history of commands Bernard ran. I didnt have time to figure out what each one does, but Im sure you can!

	[Command history](https://raw.githubusercontent.com/wiki/jlaw9/TRI_Dev/media/bernard_commands.txt)

## Data does not auto-archive or auto-delete

Yang helped us to fix a problem where the data on our PGM was not auto-deleting or auto-archiving correctly. He also instructed me that data is not auto-deleted or auto-archived until both the "data age threshold" and the "disk full threshold" criteria are met. See more at Ion's [Data Management Guide](http://mendel.iontorrent.com/ion-docs/Data-Management-Configuration_30999055.html)

Below is the history of commands Yang ran. I didnt have time to figure out what each one does, but Im sure you can!

[Command history](https://raw.githubusercontent.com/wiki/jlaw9/TRI_Dev/media/yang_commands.txt)

## Plugins won't run

After the PGM hit 100% full, the plugins would no longer run. I'm not sure why this is. I ssh'd into the pgm and checked to make sure the ionPlugin, ionCrawler and ionJobServer services were all running `sudo services /etc/init.d/ionPlugin status` (see the [troubleshooting guide](http://mendel.iontorrent.com/ion-docs/Troubleshooting_5603767.html#Troubleshooting-Processes)). I next checked the ionPlugin log file `vim /var/log/ion/ionPlugin.log` and saw an error saying "error: no suitable queues." Ah ha! Found the problem.

So I ran `qstat -f`, I could see that the queue *plugin.q* had a state of E. 

![](media/queues.png) 

Both of the available slots in *plugin.q* were in an error state so I couldn't submit anymore jobs to *plugin.q*! I ran `qstat -explain E` and it said that "queue plugin.q marked QERROR as result of job 5635's failure at host J2RL0R." I next ran `qdel 5636`, and then `qmod -c plugin.q` to clear the error state of *plugin.q* and it worked! I can now run plugins again! 



I used these sites to help me troubleshoot: 
* http://www.softpanorama.org/HPC/Grid_engine/Troubleshooting/job_or_queue_reported_in_error_state.shtml
* http://gridscheduler.sourceforge.net/howto/GridEngineHowto.html
* http://gridscheduler.sourceforge.net/howto/troubleshooting.html

## How to mount an external USB or hard drive

After rebooting the Yale TS (Torrent Suite) PGM server, the archival drives *Backup_01*, *Backup_02*, and *Backup_05* were no longer mounted.
I used [this Ion Torrent guide](http://192.168.200.41/ion-docs/Mount-a-USB-Drive_5603900.html) to help me remount the drives. 

These are the steps I performed:

1. ssh into the server
1. See what partitions and mounts are already on the server, and how much space each one has.

		df -h

1. List the drives available for mounting, and find the drives to mount.

		sudo fdisk -l

1. Mount the Backup_01 archive 

		sudo mount /dev/sdb /media/Backup_01

1. Mount the Backup_02 archive 

		sudo mount /dev/sdc /media/Backup_02

1. Mount the Backup_05 archive 

		sudo mount /dev/sdd /media/Backup_05

You should now be able to see the archive points you just mounted on the TS Browser (Data -> Data Management)

![](media/data_management.png)
