#### Floating IP Range
* 10.241.4.130-142
* Gateway: 10.241.4.129
* Mask: 255.255.255.240
* No DHCP on this subnet

#### Static ips
* Name: moc-compute.bu.edu, Address: 128.197.44.203
* Name: moc-control.bu.edu, Address: 128.197.44.202

### Private Network Static IPs

 - Deathstar
   - private: 192.168.3.254
   - private (for accessing compute node bios): 10.0.0.254
   - public: 128.197.44.203

 - mov-dhcp
   - private 192.168.3.253

 - mov-nfs
   - private 192.168.3.252

 - moc-nova
   - private [eth1]: 192.168.3.251
   - private [eth1:1](for accessing compute node bios): 10.0.0.251
   - public [eth0]:  128.197.44.202

### MOCPOC network configuration

eth0 is assigned from our DHCP server (because it is closer than BU DHCP). On the private network, PXE boot this network.

eth0:1 generate a file of local-public IPs on NFS root. Public IPs taken from pool of BU route-able static IPS.

