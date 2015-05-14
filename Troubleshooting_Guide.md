Proton / PGM Troubleshooting Guide
========================

This guide is an attempt to document the problems we ran into on the PGM and the steps we used to fix them. 
The hope is that if the problem repeats itself, we can easily fix the problem the second time.

## Troubleshooting a loss of connection between the PGM and the Proton

1. Ensure the two are on the same software version.

1. Try rebooting the TS server

1. If the PGM is giving the following errors, then check out [this email thread] and the commands Bernard ran
- "No connectivity to Torrent server"
- "No connectivity to FTP server"
- "Cannot connect to FTP server due to invalid ip address"

Bernard said: "I logged into the server and found that webserver, gridengine, celeryd services were not running. 
Started them up.  Not sure why they would not start with a reboot.  Who is your field service contact?
The dhcp service was also not running on the Torrent Server, and the PGM did not get assigned an IP address as a result."

Below is the history of commands Bernard ran. I didnt have time to figure out what each one does, but Im sure you can!

[Command history](commands.markdown)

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

		sudo mount /dev/sdc /media/Backup_01

1. Mount the Backup_02 archive 

		sudo mount /dev/sdc /media/Backup_02

1. Mount the Backup_05 archive 

		sudo mount /dev/sdc /media/Backup_05

You should now be able to see the archive points you just mounted on the TS Browser (Data -> Data Management)

![](img/data_management.png)
