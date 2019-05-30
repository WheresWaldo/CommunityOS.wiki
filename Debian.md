## Build CommunityOS From Within CommunityOS / Raspbian / Debian

CommunityOS can be built on Debian, Raspbian, or even CommunityOS. Ubuntu has a couple of unique requirements and instructions for building on Ubuntu are located here.

Several support files are necessary for building images of CommunityOS. A Community OS image is built by extracting all the files in an existing distribution and then reassembling with the items specified within the CommunityOS scripts. QEMU is used to assure that the image is compatible with Raspbian running on an ARM device.

CommunityOS build requires about 6.1 GB of free space available. You can build CommunityOS by issuing the following commands::

    sudo apt-get install -y gawk util-linux realpath qemu-user-static git p7zip-full python3
    git clone https://github.com/guysoft/CustomPiOS.git
    git clone -b master --single-branch https://github.com/WheresWaldo/CommunityOS.git
    cd CommunityOS/src/image
    wget -c --trust-server-names 'https://downloads.raspberrypi.org/raspbian_lite_latest'
    cd ..
    ../../CustomPiOS/src/update-custompios-paths
    sudo modprobe loop
    sudo bash -x ./build_dist

Note: The time for the build process will depend on the speed of your Internet connection. 20-40 minutes is a typical time frame as the build process will do a lot of software updates during the CommunityOS build.