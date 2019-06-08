# User's Guide to the Raspberry Pi / Octoprint Customizations

If you haven't gone through the [Overview](https://github.com/WheresWaldo/CommunityOS/wiki/UserGuide) page, please do so now.

This page picks up where the Overview page leaves off.

First thing to be accomplished is the configuration of the CommunityOS on the Raspberry Pi before we dive into the configuration of Octoprint.

## Configuring the Raspberry Pi

Remote connect to the Raspberry Pi using **"ssh pi@communityos.local"**. If you have setup a different URL per the [Overview](https://github.com/WheresWaldo/CommunityOS/wiki/UserGuide) page, use the new URL like this **"ssh pi@(new URL)"**

* For a Linux computer, open a terminal window and use the above command
* For Windows or Mac computers, install the program called "**putty**" and follow their instructions

The default password is "raspberry".

Once you have logged in, run the following command: **sudo raspi-config**
Use the arrow, tab, and Enter keys to navigate and select items.

1. Change the Raspberry Pi's password to match Octoprint's password. You should not leave the RPi password as the default password for security reasons.

Skip step 2 if you have already changed the network hostname per the [Overview](https://github.com/WheresWaldo/CommunityOS/wiki/UserGuide) page

2. If you have more than one 3D printer using Octoprint on the network,
   you should change the RPi's hostname. Doing so will prevent a hostname collision
   on your network.

   Example: Two printers on the network are using CommunityOS. If I attempt to access one of them using pi@communityos.local and both printers are powered up, putty won't know which printer to connect to. If I change one of the hostnames from "communityos" to "lazy", then I can access them both with a simple URL change pi@lazy.local vs pi@communityos.local

3. Once you have finished with the changes, use the Tab key to get to the "Finish" and press Enter

Disconnect from the RPi.
1. For Linux, simply type in **exit** and press Enter
2. For Windows or Mac, click in "putty" to exit

## Configuring Octoprint

Open a web browser to the appropriate URL. For a single printer, use the default of http://communityos.local
Assuming you had a second printer and changed the hostname to "lazy", you would use http://lazy.local

At this point, you have already completed the [first-run](https://github.com/WheresWaldo/CommunityOS/wiki/OctoFirstRun) of Octoprint. Now log into Octoprint as **pi** and use the appropriate Octoprint password.

At the top of the Octoprint webpage, click on the wrench icon to open the settings menu.
The first page of the Settings menu is the Serial Connection menu:

![Serial Connection](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/CommunityOS%20for%20Robo3D%20%5BOctoPrint%5D%20-%20Mozilla%20Firefox_009.png)

Change the Baudrate to **AUTO**

Next, select the Printer Profiles Menu:

![Printer Profiles](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/CommunityOS%20for%20Robo3D%20%5BOctoPrint%5D%20-%20Mozilla%20Firefox_010.png)

If the default Printer Profile does not match your printer, click on the star in the Action column to select the correct profile.

Next, select the GCODE Scripts menu:

![GCODE Scripts](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/CommunityOS%20for%20Robo3D%20%5BOctoPrint%5D%20-%20Mozilla%20Firefox_011.png)

Erase any existing script in all of the boxes. Copy over the correct printer scripts to their appropriate box (Swipe and Paste mouse operations). The "_Before print job starts_" script can be edited while in this area of Octoprint for the appropriate default settings per your printer.


###  Octoprint scripts for a C2 Printer

1. [Before print job starts](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/before-print-job-starts.txt)
2. [After print job completes](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/after-print-job-completes.txt)
3. [After print job is cancelled](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/after-print-job-is-cancelled.txt)
4. [After print job is paused](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/after-print-job-is-paused.txt)
5. [Before print job is resumed](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/before-print-job-is-resumed.txt)

### Octoprint scripts for a R2 Printer

1. [Before print job starts](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/R2-Before%20print%20job%20starts.txt)
2. [After print job completes](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/R2-After%20print%20job%20completes.txt)
3. [After print job is cancelled](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/R2-After%20print%20job%20is%20cancelled.txt)
4. [After print job is paused](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/R2-After%20print%20job%20is%20paused.txt)
5. [Before print job is resumed](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/R2-Before%20print%20job%20is%20resumed.txt)

After you have finished all of these changes, click on the **Save** button.

Lastly, Click on the System icon (looks like a circle with a 'stem') and select **Reboot System**