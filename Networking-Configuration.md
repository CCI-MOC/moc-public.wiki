### Floating IP Range

10.241.4.130-142

Gateway: 10.241.4.129

Mask: 255.255.255.240

No DHCP on this subnet

### Private Network Static IPs

 - Deathstar
   - 192.168.3.254
   - 10.0.0.254

### MOCPOC network configuration

eth0 is assigned from our DHCP server (because it is closer than BU DHCP). On the private network, PXE boot this network.

eth0:1 generate a file of local-public IPs on NFS root. Public IPs taken from pool of BU route-able static IPS.

