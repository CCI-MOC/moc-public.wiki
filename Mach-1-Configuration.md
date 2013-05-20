## Hardware
__Head Node__: 1 desktop with 32 GB memory, 2 nics, public and private network. Will run the following KVM instances:

* PXE server
* Puppet master
* Openstack control node (for now, including all services other than computer)

__Compute Nodes__: 6 desktops with 4 GB ram each, 2 nics, public and private network. Will run only Openstack compute. 

## PXE Server
* BCCD install on KVM instance bridged to the private network. 
* Points to NFS file system.

## Compute Nodes
* Ramdisk for operating system
* Openstack Instances ephemeral storage stored on local disk.