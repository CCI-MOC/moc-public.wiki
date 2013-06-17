We are running a three-node openstack solution with controller moc-compute-01 and compute nodes moc-compute-05 and moc-compute-0B.  Each machine has two NICs; eth0 is the public network (that is, the MOC network behind moc-gateway's NAT), and eth1 is the private network.  The private network comprises three ethernet cables and a dumb switch.

Networking has to be set up independently, to make sure the private network is set up correctly.  So, add to rc.local:

    ifconfig eth1 up promisc

or if you want

    ip link set eth1 up promisc on

We installed with packstack, with both quantum and cinder disabled.  The private network was set as eth1 and the public as eth0.

Everything works!!!!

If you want to use floating IPs, you should use the nova command-line tool to set the.  (Use float-ip-bulk-list, floating-ip-bulk-delete, floating-ip-bulk-create.  The latter two take CIDR notation.)  Then remember that you must edit the security rule to allow incoming connections.  We allowed TCP on port 22 from 0.0.0.0/0:  SSH connections from anywhere on the internet.  This works!