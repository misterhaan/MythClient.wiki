This guide explains how to set up and use MythClient to watch MythTV recordings on a Windows PC.

## Install MythClient
MythClient provides both a 64-bit and a 32-bit installer.  Download the right one for your system from [track7’s .net section](http://www.track7.org/analogu/net/mythclient).  If you don’t know which one is right for you, it’s probably the 64-bit installer.  This guide will assume the 64-bit installer is right — if you need to use the 32-bit installer the steps are almost identical.

The download is an MSI installer file.  To install MythClient, run that file.  The installation wizard window comes up to introduce itself.  Click *Next* to advance to the setup type window.  Click the button for *Typical* to install MythClient to the default location with a start menu shortcut.  You may alternately choose *Custom* to specify an alternate install location, install a desktop shortcut, or avoid installing the start menu shortcut.  Click *Install* to install MythClient.

## Configure MythClient
When MythClient first launches, it will start with the configuration window.  Once the MythTV server name is configured it will start with the main window for subsequent launches.

![](http://wiki.track7.org/wiki/images/c/c2/mythclient-setup.png)

Enter the name or IP address of your MythTV server in the first field, and update the port in the second field if you’re not using the default services port in MythTV (6544).  Use the *Test* link to verify that the MythTV Service API is accessible — it will launch in the default browser.  Enter the path to MythTV recording files in the third field.  This is generally a UNC path (starts with two backslashes) or a path on a mapped drive letter.  The directory should video files (probably mpg and / or ts) and probably some image files (png and / or jpg).  MythClient only uses the video files.

To change any of these settings in the future, click the three-dot icon in the upper right corner of MythClient to get back to this window.