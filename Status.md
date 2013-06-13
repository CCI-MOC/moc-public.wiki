We are running a two-node openstack solution on moc-compute-01 and moc-compute-0B, the latter being a compute node.  Each machine has two NICs; eth0 is the public network (that is, the MOC network behind moc-gateway's NAT), and eth1 is the private network.  The private network comprises a single ethernet cable between the two NICs.

We installed with packstack, with both quantum and cinder disabled.  eth1 was set as the private network both times, and eth0 as the public.

After rebooting, you can ran the iptables udp checksum fix,

    iptables -A POSTROUTING -t mangle -p udp --dport bootpc -j CHECKSUM --checksum-fill

but it looks likes it's unnecessary.  However, every time you boot, you must bring up the eth1 NICs manually on both machines

    ifconfig eth1 up promisc

Everything works!!!!

If you want to use floating IPs, you should use the nova command-line tool to set the.  (Use float-ip-bulk-list, floating-ip-bulk-delete, floating-ip-bulk-create.  The latter two take CIDR notation.)  Then remember that you must edit the security rule to allow incoming connections.  We allowed TCP on port 22 from 0.0.0.0/0:  SSH connections from anywhere on the internet.  This works!