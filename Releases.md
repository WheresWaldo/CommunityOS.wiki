# How to use releases on your 3D printer?

Download the image from the Releases link

Unzip the image and install it to an sd card like any other Raspberry Pi image

Configure your WiFi by editing communityos-wpa-supplicant.txt on the root of the flashed card when using it like a thumb drive

Boot the Pi from the card

Log into your Pi via SSH (it is located at communityos.local if your computer supports bonjour or the IP address assigned by your router), default username is "pi", default password is "raspberry". Run sudo raspi-config. Once that is open:

Change the password via "Change User Password"
Optionally: Change the configured timezone via "Localization Options" > "Timezone".
Optionally: Change the hostname via "Network Options" > "Hostname". Your CommunityOS instance will then no longer be reachable under communityos.local but rather the hostname you chose postfixed with .local, so keep that in mind.
You can navigate in the menus using the arrow keys and Enter. To switch to selecting the buttons at the bottom use Tab.

You do not need to expand the filesystem, current versions of CommunityOS do this automatically.

OctoPrint is located at http://communityos.local and also at https://communityos.local. Since the SSL certificate is self signed (and generated upon first boot), you will get a certificate warning at the latter location, please ignore it.

To install plugins from the commandline instead of OctoPrint's built-in plugin manager, pip may be found at /home/pi/OctoPrint/bin/pip. Thus, an example install cmd may be: /home/pi/OctoPrint/bin/pip install <plugin-uri>

If a USB webcam or the Raspberry Pi camera is detected, MJPG-streamer will be started automatically as webcam server. OctoPrint on CommunityOS ships with correctly configured stream and snapshot URLs pointing at it. If necessary, you can reach it under http://communityos.local/webcam/?action=stream and SSL respectively, or directly on its configured port 8080: http://communityos.local:8080/?action=stream.

CuraEngine is installed and OctoPrint ships pre-configured with the correct path to utilize it for on-board-slicing. Just import a Cura Slicing Profile in OctoPrint's settings and start slicing directly on your Pi.