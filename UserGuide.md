# The CommunityOS user's guide

Overview on starting up CommunityOS for the first time. Creating a CommunityOS image and placing the image onto a SDcard is covered elsewhere in this Wiki.

Before we get started with this walk-through, be sure to edit the communityos-wpa-supplicant.txt file mentioned [here](https://github.com/WheresWaldo/CommunityOS/wiki/Releases)

While you are at it, also check the communityos-hostname.txt file and make sure the contents says **communityos.local**

If the communityos-hostname.txt file is empty, take a minute and edit the file. Add **communityos.local** to the file and save it out.

At this point, the SDcard is ready to be inserted into the C2 / R2 printer's Raspberry Pi (RPi) computer.

Remove the existing SDcard from the RPi and insert the CommunityOS SDcard in place of it.

Power up the C2 / R2 printer. In around 30 seconds, you will see the **CommunityOS** logo on the screen.

After roughly 1 minute (or slightly more), an stylish octopus image will appear stating that it is waiting on a connection to Octoprint (similar to this image):

![Octopus image](https://github.com/WheresWaldo/CommunityOS/blob/devel/media/error-R2.png)