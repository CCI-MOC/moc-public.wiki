## Immediate

* automate configuration of PXE? without BCCD. Expand documentation here: [[Ubuntu PXE boot]]
* use nova-networking single host flat DHCP server, puppet install openstack on some nodes
* Get bios unlocked on Luey (need to get from Paul)

## Done
* script the BIOS power cycle (Andrew pythoned it: [[Power Cycling]])
* Assign fixed ip to NFS server, tftp server
* automate networking: edit /etc/network/interfaces the networking for deathstar (george)
* have DHCP server assign fixed IP address for each MAC address (george + Dan)
* Purge BCCD from the universe

## Longer term
* figure out how we are going to configure stateless servers so we don't blow up ramdisk... huge install through puppet
* scalable model for PXE, bittorrent...?
* monitoring open stack deployment

## This morning 5/28
* ssh into nova-network VM
* from nova-network VM

** make sure you can ping a couple comps in the pxe boot cluster

** if you can't -- figure out why with George/Dan K

** set up a puppet master node on nova-network VM! use tutorial: https://github.com/stackforge/puppet-openstack  and  https://github.com/CCI-MOC/moc-public/wiki/MOCPOC:-Puppet-Openstack-Install