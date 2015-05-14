PGM Troubleshooting Guide
========================

This guide is an attempt to document the problems we ran into on the PGM and the steps we used to fix them. 
The hope is that if the problem repeats itself, we can easily fix the problem the second time.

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
