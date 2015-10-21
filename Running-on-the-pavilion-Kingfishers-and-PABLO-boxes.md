# The PABLO boxes

### Connecting to the PABLO boxes from an Ubuntu computer  

All PABLO boxes are set up with a static IP address of "192.168.254.100". To initially connect to the box, plug in power and the Ethernet cable to your computer, and create a static Ethernet connection on your computer with the following settings:

    Method: Manual
    Address: 192.168.254.1
    Netmask: 255.255.255.0
    Gateway: 0.0.0.0
    DNS Servers: 8.8.8.8

You should now be able to ssh into the PABLO box via:

    ssh student@192.168.254.100

The password is available from the lab instructor. This Ethernet connection may have some issues, and may close after a few minutes. You must quickly edit the /etc/network/interfaces file on the PABLO box to add a gateway address, as follows:

    auto lo  
    
    iface lo inet loopback  
    iface eth0 inet dhcp  
    
    auto eth0:1  
    iface eth0:1 inet static  
      address 192.168.254.100  
      gateway 192.168.254.1  
      netmask 255.255.255.0  
      dns-nameservers 8.8.8.8 8.8.4.4  

Then restart the networking service using:

    sudo service networking restart

A direct and stable Ethernet connection to the PABLO box should now be established.

### Setting up internet sharing to the PABLO boxes  

With help from:  <https://www.raspberrypi.org/forums/viewtopic.php?t=6997&p=87671>

Now that an Ethernet connection has been established, we would like to download our git repository onto the PABLO box. To setup Ethernet sharing, firstly make sure that your computer is connected to the internet via WiFi. Then enter the following commands in a terminal on your computer:

    sudo iptables --table nat --append POSTROUTING --out-interface wlan0 -j MASQUERADE
    sudo iptables --append FORWARD --in-interface eth0 -j ACCEPT
    sudo sh -c "echo 1 > /proc/sys/net/ipv4/ip_forward"

Then ssh into the connected PABLO box, and restart the networking service again via:

    sudo service networking restart

Now try pinging google.com on the PABLO box:

    ping google.com

You should see bytes returned from the google server. These internet sharing steps must be performed every time your computer is rebooted.

### Connecting the PABLO boxes to the Kingfisher vehicles  

After downloading or modifying code on the PABLO box, we would like to connect the PABLO box onto a Kingfisher vehicle in order to run a custom mission. To get this to work, we must revert the network connection to its default state, by removing the gateway we initially added. Modify the /etc/network/interfaces file so that it is back to the default as follows (or comment out the gateway line):

    auto lo  
    
    iface lo inet loopback  
    iface eth0 inet dhcp  
    
    auto eth0:1  
    iface eth0:1 inet static  
      address 192.168.254.100  
      netmask 255.255.255.0  
      dns-nameservers 8.8.8.8 8.8.4.4 

And again, restart the networking service using:

    sudo service networking restart

### Copying a PABLO SD card

If you have a PABLO SD card that has everything set up as you would like, you can copy an image of it to your computer. Be careful with these instructions! Using the dd tool will write over whatever file system you point to, so proceed with caution!!! Also, note that the image will be the entire size of the SD card (e.g. 16/32GB).

Use the following - you should install pipeviewer, pv, and check where the disk is mounted:

    sudo apt-get install pv
    sudo fdisk -l

in our case the disk is mounted at /dev/mmcblk0, and it contains a number of partitions. First un-mount all partitions:

    sudo umount /dev/mmcblk0p*

Make sure that the lock is off on your SD card reader! Then copy the SD image to your computer via:
    
    sudo dd bs=4M if=/dev/mmcblk0 | pv | dd of=PABLO13.img

where /dev/mmcblk0 is the mounting point of the SD card, and PABLO13.img is the name of the image file you create. 

You can then put this image onto a new SD card. Insert the new SD card, and again verify its name and unmount it using:

    sudo fdisk -l
    sudo umount /dev/mmcblk0

Make sure that the lock is off on your SD card reader! Now write the image (note that writing to a new SD card is approximately 10 times slower - for a 16GB image, it may take 70 minutes or so):

    sudo dd bs=4M if=PABLO13.img | pv | dd of=/dev/mmcblk0

You must then change the hostname on this new SD card to allow it to be available over the pavilion WiFi network. Insert the SD card into a PABLO box Raspberry Pi, then run:

    sudo raspi-config

Then select 8-Advanced Options then A2 - Hostname from the menus. Click OK to the convention instructions, and change the hostname appropriately. The convention is to use PABLOxx where xx is the box number.

#### Possible Issues

You may run into some issues when trying to write the image to a new SD card. If its a permissions error, you can change the permissions of the mount point using:

    sudo chmod 777 /dev/mmcblk0

You can also 'zero out' the SD card using the following command, clearing out all data:

    sudo dd bs=4M if=/dev/zero | pv | dd of=/dev/mmcblk0

You can check the permissions of the mount point using:

    ls -l /dev/mmcblk0

If there is superuser permission to write, but sudo still does not work, you can login to root (sudo su), then try writing the image again:

    dd bs=4M if=PABLO13.img | pv | dd of=/dev/mmcblk0

# The Kingfisher vehicles

### Preparing code for the Kingfisher vehicles

Since we are using PABLO boxes, setting up code for the Kingfisher vehicles should simply be a two line change to your ./launch_vehicle.sh script of your mission - at the top of this script you usually have:

    # M200_IP
    #  Emulator running on same machine as vehicle:     localhost
    #  Emulator running on different machine:           IP address of that machine (often 192.168.2.1)
    #  Actual evan vehicle:                             192.168.5.1
    #  Actual felix vehile:                             192.168.6.1
    #M200_IP="localhost"
    #M200_IP="192.168.254.1"
    M200_IP="192.168.7.1"

    # SHORE_IP
    #  Emulation, shoreside running on same machine as vehicle: localhost
    #  Emulation, shoreside running on a different machine:     IP address of that machine (often 192.168.2.1)
    #  Actual vehicle:                                          IP address of the shoreside computer
    #SHORE_IP="localhost"
    #SHORE_IP="192.168.254.1"
    SHORE_IP="192.168.1.201"
 
The M200_IP, and SHORE_IP variables can be configured to either allow for all simulation on a single machine (select "localhost" for both), emulation of the vehicle and shoreside on one machine to which the PABLO box is connected (select "192.168.254.1" for both, which is the IP of the connected machine), or actual deployment on the vehicle (select "192.168.X.1" for M200_IP, where X is the number corresponding to the alphabetical value of the first letter of the Kingfisher, and select "192.168.1.X" for the SHORE_IP, where X is selected to be the IP of the shoreside computer given via dhcp connection to the pavilion WiFi.

### Sample Kingfisher missions

In this repository there are a few sample Kingfisher missions under the directory 'missions/pavilion_tests'. The simplest mission is the DriftingTarget mission, upon which all other missions are based. We explain a bit about this mission here.

#### The DriftingTarget mission in simulation

The DriftingTarget mission is set up by default for simulation of all vehicles on a single machine. The mission can be simulated as follows:

In one terminal, run:

    ./launch_shoreside.sh 10

to begin shoreside simulation at 10 times warp. In another terminal run:

    ./launch_vehicle.sh -e 10

to begin vehicle simulation of the 'Evan' vehicle at 10 times warp. You can run with flags ranging from -e to -x, in as many terminals as you'd like, for a total of 20 vehicles. You should now see the 'Evan' vehicle on the shoreside gui. You can now deploy the vehicle by pressing the DEPLOY button (or by selecting the DEPLOY group in the ACTION drop-down menu - you can also station-keep, return etc.) and the vehicle will move to a target position and stay there while drifting. This target position can be changed by selecting the corresponding vehicle from the MOUSE_CONTEXT drop-down menu and clicking at a desired position.

#### The DriftingTarget mission via emulation

To emulate the mission with the PABLO box connected to your machine, you must first get and build the moos-ivp-kfish repository:

    svn co https://oceanai.mit.edu/svn/moos-ivp-kfish/trunk moos-ivp-kfish
    cd moos-ivp-kfish
    ./build.sh --emulator

and add the executables to your shell path. Now, in one terminal, while in the DriftingTarget directory, run:

    ./launch_shoreside.sh

In another terminal, while in the moos-ivp-kfish/missions/m200Emulate directory, run:

    ./launch.sh

Finally, on the connected PABLO box, edit the launch_vehicle.sh script in the DriftingTarget directory so that the SHORE_IP and M200_IP variables point to the IP of your connected machine. Then run:

    ./launch_vehicle.sh -e

As before, you should see the 'Evan' vehicle appear on your shoreside gui.

#### The DriftingTarget mission on the actual Kingfisher vehicle

This time, connect the PABLO box properly to the Kingfisher vehicle (see instructions below). Then on your shoreside computer, run:

    ./launch_shoreside.sh

SSH into the Kingfisher vehicle (see instructions below), edit the ./launch_vehicle.sh script so that the SHORE_IP is set to your computer connected to the pavilion WiFi network, and the M200_IP is set to the IP of the correct Kingfisher vehicle, and run:

    ./launch_vehicle.sh -e

where the option corresponds to either the 'Evan', 'Felix' or 'Gus' Kingfisher. As before, the vehicle should appear on you shoreside gui. 

### Deploying the Kingfisher vehicles

#### Preparing

- Make sure the PABLO box network is correctly set up for connection to the Kingfisher (see instructions above).
- Make sure that all connections are watertight, both on the PABLO box and on the Kingfisher vehicle.
- Open the payload section of the Kingfisher, and connect the Ethernet plug of the PABLO box into the corresponding pin of the vehicle, and screw down tight.
- Get a 12V battery from the lab instructor, and plug it into the 12V to 5V converter.
- Get a Kingfisher battery from the lab instructor and place it into the battery bay, locking down its clips.
- Switch on the Kingfisher vehicle, and let it boot for approximately 30 seconds.
- Plug in the 5V converter into the PABLO box power jack.
- Close the payload bay.
- The Kingfisher is now ready for deplyoment!

#### Deploying

- Run your mission dockside to make sure everything is operating correctly.
- Push the vehicle into the water aft-first, then rotate it so that it is pointing away from the dock.
- Get the correct remote control from the lab instructor - flip the bottom right toggle switch, then the top left switch to enable remote control, flip toggles to disable.
- Deploy the vehicle from your shoreside computer!

# The Hover Kayak vehicles

