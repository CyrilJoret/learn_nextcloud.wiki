# Steps

## On the host
* Install a virtualisation solution (VirtualBox, HyperV, Qemu, ....)
* Install Vagrant
* Create a Vagrant VM with the box **generic-x64/debian12** and a bridge network

## On the VM
* SSH in the Vgarant VM
* Set a static IP to the VM
* Install docker (apt package docker.io)
* Add vagrant user to docker group
* Create a container for Postgres
* Create a container for NextCloud
* 
