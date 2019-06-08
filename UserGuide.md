# The CommunityOS user's guide overview

This page is an overview on starting up CommunityOS for the first time. Creating a CommunityOS image and placing the image onto a SDcard is covered elsewhere in this Wiki.

Before we get started with this walk-through, be sure to edit the _**communityos-wpa-supplicant.txt**_ file mentioned [here](https://github.com/WheresWaldo/CommunityOS/wiki/Releases)

If you have more than one CommunityOS based printers on your network, you will need to give one or more of the printers a different network host name than the default of the URL _communityos.local_.

In the same directory as _**communityos-wpa-supplicant.txt**_ and using a text editor [ _Linux -> nano; Windows -> notepad; Mac -> sublime_ ], enter the desired network host name (like _lazy-person.local_ or _second-printer.local_ as examples). Make sure the URL ends in "**_.local_**" just like the given examples.

Then save the URL as a file called _**communityos-hostname.txt**_ and exit the editor.

Do a proper unmounting of the SDcard from the host computer. The procedure will vary per the host computer's OS

At this point, the SDcard is ready to be inserted into the C2 / R2 printer's Raspberry Pi (RPi) computer.

Remove the existing SDcard from the RPi and insert the CommunityOS SDcard in place of it.

Power up the C2 / R2 printer. In around 30 seconds, you will see the **CommunityOS** logo on the screen.

After roughly 1 minute (or slightly more), an stylish octopus image will appear stating that it is waiting on a connection to Octoprint:

![Octopus image](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/octo.png)

Once you see this image, open a web browser on your host computer. Navigate to URL **communityos.local**  _**( or the URL which you saved in the _communityos-hostname.txt_ file )**_  and walk through the "first run" of Octoprint.

    1) Click on the **Start** button
    2) Enter **pi** as the user
    3) Enter an Octoprint password. This password is separate from the 
       RPi password. I recommend using the printer serial-number as the 
       password. However, you can use something different.
    4) Click on **Next** and then click on the **Keep remote access 
       enabled** button
    5) Click on **Next** and decide on whether or not to enable anonymous 
       tracking. Click on the appropriate button and then the **Next** 
       button.
    6) Read the warnings and cautions. Then click on the **Finish** 
       button.

Once you have completed the configuration of Octoprint, then restart Octoprint.