## immediate
* Assign fixed ip to NFS server, tftp server
* automate networking: edit /etc/network/interfaces the networking for deathstar (george?)
* have DHCP server assign fixed IP address for each MAC address (george + Dan)
* script the BIOS power cycle (Andrew is python-ing it)
* use nova-networking single host flat DHCP server
* automate configuration of PXE? with out BCCD. Expand documentation here: [[Ubuntu PXE boot]]


## Longer term
* figure out how we are going to configure stateless servers so we don't blow up ramdisk... huge install through puppet
* scalable model for PXE, bittorrent...?
* monitoring open stack deployment