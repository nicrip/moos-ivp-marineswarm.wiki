## The PABLO boxes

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

With help from:  https://www.raspberrypi.org/forums/viewtopic.php?t=6997&p=87671  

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

## The Kingfisher vehicles