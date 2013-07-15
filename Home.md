This is the public wiki page for the Massachusetts Open Cloud (MOC).

* [[Getting Started]]
* [[People]]

### Project Pages
* [[Status]]: Current status
* [[TODO]]: Current, continually edited todo list.
* [[Projects]]: Long term project page.
* [[Related]]: Projects we should read up on
* Google document describing current thinking on shared provisioning layer is available [here](https://docs.google.com/document/d/110avjh50FpwprMdMb_z2LS8n2TjUsh2xbSqHm3qAAOw/edit?usp=sharing)

### MOC-POC

The Massachusetts Open Cloud Proof of Concept (MOC-POC (pronounced mock-pock)) configuration pages.

* [[MOCPOC 0 Configuration]] - general configuration overview
* [[Death-Star-VM-configuration]] - how VMs on front end deathstar server are configured
* [[Networking Configuration of MOC POC]] - Primarily, the IP space of the MOCPOC (public, private and management)
* [[Optiplex Configuration]] - compute node bios configuration

### How things work

* [[Ubuntu PXE boot image]] - how to create an Ubuntu Image to PXE boot from
* [[PXE tftp dhcp server setup]] - how we set up nodes to be stateless and PXE booted with root NFS root file system
* [[Power Cycling]] - how to power cycle the servers
* [[KVM How To]] - some notes on using KVM
* [[MOCPOC: Puppet Openstack Install (on Ubuntu)]] - how we configured Puppet to configure OpenStack, before transitioning to CentOS.
* [[MOCPOC: Puppet Openstack Install (on Centos)]] - using Packstack to install Openstack on CentOS
* [[Fuel Openstack Install (on Centos)]] - using Fuel to install Openstack on CentOS
* [[VLAN settings on the switch]] - VLAN settings

### Notes
* for some debugging hints, look at: http://vmartinezdelacruz.com/logging-and-debugging-in-openstack/