How To Create a New TS Plugin
========================

Torrent Suite (TS) Plugins can be created and/or modified without too much hassle. This page should get you started. This document assumes you already have experience [running plugins](https://github.com/jlaw9/QCRunTransfer/wiki#running-the-plugin) and experience on the command line. 

## Overview
Many TS plugins can be run from the TS browser and from the command line (for example, the coverageAnalysis and variantCaller plugins). This is because the code is stored on the server. The code for the plugins is stored on the TS server in the directory `/results/plugins`. 

When you submit a plugin to be run, the TS server takes the settings you specified, and runs the bash script `launch.sh` (located in the plugin's directory i.e., `/results/plugins/QCRunTransfer/launch.sh`) which calls the main code (i.e., `/results/plugins/QCRunTransfer/driver.pl`). How does it "take the settings you specified" you ask? Good question. I'm not sure how it happens, but after starting the plugin, the settings are stored as bash environment variables that can be accessed in your script. For example, the ip address specified in the plugin is stored as the bash variable PLUGINCONFIG__IP. This can be accessed in perl using  something like `my $SERVER_IP = $ENV{"PLUGINCONFIG__IP"};` or in python with `ip_address = os.environ['PLUGINCONFIG__IP']`

## Getting Started

1. Try copying a plugin (`cp -r QCRunTransfer PluginTest` - QCRunTransfer is the plugin I created), and making a simple modification so you can see how things run (open `launch.sh` and comment out the line `run "perl ${DIRNAME}/scripts/driver.pl";`, or change it to be `echo "Hello World"` or something.

2. Open the TS Browser, go to settings -> plugins, and then enable your new plugin `PluginTest` (see [Step 2 of Installing the Plugin](https://github.com/jlaw9/QCRunTransfer/wiki#installing-the-plugin) for specific instructions).

3. Open any run report, click "Select plugins to run", find yours, and then try running it! (see [Running the Plugin](https://github.com/jlaw9/QCRunTransfer/wiki#running-the-plugin) for specific instructions)

4. To see the plugin log, or the output of your plugin, click on the drop-down arrow on the far right side of the plugin of your screen (step 6 of Running the plugin shows it).

#### To Edit the Code 
You can change the script that `launch.sh` calls from `driver.pl` to anything you want. If you plan to use this plugin on multiple machines, make sure to copy and update the code of each of them.

#### To edit the settings entered by the user from the TS browser
The file `instance.html` is opened when the plugin is selected to run. To edit the settings specified by the user, edit the html starting on line 122. Whatever is stored as the `name=` variable of lines 127 - 137 will be stored as a bash environment variable (i.e., `name=foobar` would be PLUGINCONFIG_FOOBAR).

#### Accessing the output files
The standart_output of whatever script you run can be accessed in the file `drama_stdout.txt` of the `plugin_out/Plugin.XXX` directory of the run you used to run the plugin (i.e., running QCRunTransfer on B_036 Run3, the output would be in: `Auto_user_Mercury-470-PNET_T036_Run3_E16_A_871_1702/plugin_out/QCRunTransfer_out.3793` on mercury (192.168.200.41). I believe the output is auto-deleted after a certain # of days, so a lot of the plugin output might not be there anymore).

The plugin system also stores many other variables. I believe the file `startplugin.json` contains all of the settings set by the plugin, so you can use any of those. I had once found a plugin that prints out all of the bash variables set by the plugin to a file, but I can't remember what or where that plugin is now. 

Good luck and Have fun! If you have any questions, you can contact me at jeffreynlaw@gmail.com.