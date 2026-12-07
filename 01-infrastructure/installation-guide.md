# Installation & Setup of Ubuntu
I followed a standard installation of an Ubuntu server, ensuring I installed OpenSSH when prompted. 

For my server identity, I set the following:

My name: Dough Company IT

Server name: pizza-server-01

Username: labadmin

After a first successful login, I ensured that everything was as I expected. Using the following commands, I checked: 

The name of the host server - hostname

Ensured correct distribution version - lsb_release -a

RAM available - free -h

Disk space available and used - df -h

IP address - ip addr

My user - whoami

My privileges - sudo whoami

After making sure everything was correct, I then used the package manager APT to update and upgrade the available packages for Ubuntu. 

Using the following commands: sudo apt update & sudo apt upgrade -y

I then rebooted my server and checked for any remaining updates. I didn’t have any, so I shut the server down again and took my first snapshot of the server in VirtualBox and named it Fresh Ubuntu install.

Find examples of evidence of code in (screenshots/02-install-evidence.png)
