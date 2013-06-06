#### Owned Floating IP Range
* 10.241.4.130-142
* Gateway: 10.241.4.129
* Mask: 255.255.255.240
* No DHCP on this subnet
* Route-able within BU only

#### Owned static ips
* Name: moc-compute.bu.edu, Address: 128.197.44.203
* Name: moc-control.bu.edu, Address: 128.197.44.202

#### MOCPOC cluster IPs:

 - Deathstar ([[Death Star VM configuration]])
   - private: 192.168.3.254
   - private (for accessing compute node bios): 10.0.0.254
   - public: 128.197.44.203

 - VMs on Deathstar:
   - moc-dhcp
     - private 192.168.3.253

   - moc-dns
     - private 192.168.3.248

   - moc-nfs
     - private 192.168.3.252

   - moc-ntp
     - private 192.168.3.249

   - moc-nova
     - private [eth1]: 192.168.3.251
     - private [eth1:1](for accessing compute node bios): 10.0.0.251
     - public [eth0]:  128.197.44.202

   - moc-gateway
     - private 192.168.3.250

   - moc-puppeteer
     - private 192.168.3.71

 - All compute nodes: 
   - eth0 is connected to the private network and the IP assigned from the moc-dhcp DHPC server.
   - moc-dhcp gives private address in range 192.168.3.1-31

   - moc-puppet-master
     - private: 192.168.3.249
     - public: 128.197.44.202

   - moc-puppet-client
     - private: 192.168.3.80
