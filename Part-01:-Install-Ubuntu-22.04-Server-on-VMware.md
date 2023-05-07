# Install Ubuntu 22.04 Server on VMware Workstation Player 17

## Set ISO image
Set ISO image location as the following screenshot below.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install01.png]]

Then click next.

## Select Operating System
Select **Linux** as operating system as screenshot below and click next.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install02.png]]

## Set Virtual Machine Name and Location
Set name for the virtual machine, for my case I named it master. Then set the virtual machine location.
Please see screenshot below.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install03.png]]

Then click next.

## Specify Disk Capacity
Specify disk size in GB. Also set option to store virtual disks. It might be single file or multiple file. My recommendation is multiple files. See the screenshot below and then click next.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install04.png]]

##  Check hardware requirements
The following screenshot shows the hardware configuration. We can change it based on our hardware configuration.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install04.png]]

Click next.

## Install and Configure Ubuntu
### Configure language
Configure language as following screenshot below:

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install08.png]]

### Check version update
The following windows asks if you want to update installer, as we're installing 22.04 LTS so we don't need update for now. So select ```Continue without updating``` and press enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install09.png]]

### Configure keyboard layout
Configure keyboard layout, it should get automatically. Also you can choose keyboard layout manually. Please see the following screenshot, select ```done``` and press enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install10.png]]

### Install 
Choose type of install as screenshot below. Either you choose ```Ubuntu Server``` or ```Ubuntu Server (minimized)```. Ubuntu Server (minimized) will install very few necessary packages. Like OpenSSH server package will not be installed with this minimized installation. Select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install11.png]]

## Configure network
Configure network as following screenshot below, select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install12.png]]

The following screen shows if network need to configure proxy address. For now leave it blankm select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install13.png]]

The following screen shows the ubuntu archives mirror. It'll identify automatically. If you want to change then change it. For example if you want to get packages from ubuntu main server then set mirror. Otherwise leave it as it is, select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install14.png]]

### Configure Storage
As we're installing OS via VMWARE, we can use entire disk. Otherwise we need to configure storage on manual way. I'll show how to configure storage manually on another article. For now leave it as it is, select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install15.png]]

The following screenshot will describe the storage configuration, selelct done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install17.png]]

It'll ask you for confiramtion with warning message. Just select continue and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install19.png]]

### Profile Setup
Now you can see the screen live the following screenshot. Write down user-name, name, password etc. select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install20.png]]

For my case I've filled up with the following way.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install21.png]]

### Install OpenSSH server
As I've chosen ```Ubuntu Server``` instead of minimized version, it'll ask if you want to install OpenSSH server for remote access as screenshot below.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install21.png]]

### Final preparation
Now you show show the screen live the following screenshot. For now we don't need to install those extra packages. We can install them later. So select done and press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install26.png]]

## Installation
Now install will start. You should show the following screenshot.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install28.png]]

After completion of installation you should show the screen like the following screenshot.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install30.png]]

Select ```Reboot now``` and press Enter.

Finally you should show the screen like the following screenshot. Press Enter.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install31.png]]

Installation completed successfully. 

## Check Installation
Now login to OS via VMWARE player. You should show the screen like the following screenshot.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install33.png]]

From terminal write username then press Enter. Then write password and press Enter. You should show the screen like the following screenshot.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install33.png]]

After successful login please enter the following command to check if it can update packages from ubuntu archives.
```sudo apt-get update```

You should show the screen like the following screenshot.

[[https://github.com/rabbicse/microservices/blob/master/screenshots/ubuntu-server-install34.png]]

Done!!! 