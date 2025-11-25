# Steps

## On the host - Set a vagrant VM
* Install a virtualisation solution (VirtualBox, HyperV, Qemu, ....)
* Install Vagrant
* Create a Vagrant VM with the box **generic-x64/debian12** and a bridge network

## On the Vagrant VM - Start Nextcloud with docker
* SSH in the Vgarant VM
* Set a static IP to the VM
* Install docker (apt package docker.io)
* Add vagrant user to docker group
* Create a container for Postgres
* Create a container for NextCloud

## In Nextcloud - Make the first connexion
* Connect to the nextcloud web interface
* Set an admin acount and a connexion to the postgres DB
* Activate **External storage support**


