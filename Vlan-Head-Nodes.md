Here we describe how the default vlan head nodes are configured

# virtual machine setup

The Vm is given 2 nics, one attached to our public network (eth0), and
one attached to the vlan for which it is responsible (eth1).

# OS

We use centos 6.4. In addition to the base install, we need to add the
following packages:

 - dhcpd
 - tftp-server
 - syslinux-tftpboot

We only want the dhcp server listening on eth1, so modify
`/etc/sysconfig/dhcpd` to look like:

    DHCPDARGS=eth1

The `syslinux-tftpboot` package installs the pxelinux bootloader in
`/tftpboot`, but by default tftpd is configured to serve files from
`/var/lib/tftpboot`. Therefor we should edit`/etc/xinet.d/tftp`,
changing:

    server_args = -s /var/lib/tftpboot

to:

    server_args = -s /tftpboot

/etc/dhcp/dhcpd.conf looks like:

    default-lease-time 36000;
    max-lease-time 36000;
    allow booting;
    allow bootp;
    authoritative;

    subnet 192.168.12.0 netmask 255.255.255.0 {
        range 192.168.12.0 192.168.12.127;
        option broadcast-address 192.168.12.255;
        filename "/pxelinux.0";
    }

set up the services to start on boot:

    chkconfig dhcpd on
    chkconfig --type xinetd tftp on

Note that the tftp server is launched via xinetd.

Before dhcpd will start, we need to configure eth1 so that it's on the
specified subnet. Do this by edting
`/etc/sysconfig/network-scripts/ifcfg-eth1` to include the following:

    ONBOOT=yes
    BOOTPROTO=none
    BROADCAST=192.168.12.255
    NETWORK=192.168.12.0
    NETMASK=255.255.255.0
    IPADDR=192.168.12.254
    USERCTL=no

Then, make sure all requisite serves are running:

    service network restart
    service dhcpd start
    service xinetd start

To actually boot something, you'll need to create a config file for
pxelinux under `/tftpboot/pxelinux.cfg/`.
