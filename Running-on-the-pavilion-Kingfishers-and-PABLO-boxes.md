## Connecting to the PABLO boxes from an Ubuntu computer  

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