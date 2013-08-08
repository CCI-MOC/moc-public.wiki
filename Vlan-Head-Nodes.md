Here we describe how the default vlan head nodes are configured

# virtual machine setup

The Vm is given 2 nics, one attached to our public network (eth1), and
one attached to the vlan for which it is responsible (eth0).

We also add a filesystem device, mode should be 'mapped', source should be
`/var/lib/headnode-config/${vlan_number}`, we're using `/etc/moc` as a target
(note that this is just a tag; it doesn't place any constraints on where the vm
actually mounts the filesystem), and we make the filesystem readonly

Note that the directory in question *must* exist, or the vm will not start,
giving an error message along the lines of 'Connection reset by peer'.

Also, (on ubuntu) the apparmor profile for libvirt needs to be adjusted to provide read
access to this directory. We did this by simply adding:

    /var/lib/headnode-config/** r,

To the end of `/etc/apparmor.d/abstractions/libvirt-qemu`.

# OS

We use ubuntu 12.04. In addition to the base install, we need to add the
following packages:

 - isc-dhcp-server
 - tftpd-hpa
 - python-pkg-resources
 - python-requests
 - syslinux-common

We only want the dhcp server listening on eth0, so modify
`/etc/default/isc-dhcp-server` to contain:

    INTERFACES="eth0"

copy these files from `/usr/lib/syslinux` to `/var/lib/tftpboot`:

 - `pxelinux.0`
 - `menu.c32`
 - `memdisk`
 - `mboot.c32`
 - `chain.c32`

/etc/dhcp/dhcpd.conf looks like:

    default-lease-time 36000;
    max-lease-time 36000;
    allow booting;
    allow bootp;
    authoritative;

    subnet 192.168.10.0 netmask 255.255.255.0 {
        range 192.168.10.0 192.168.10.127;
        option broadcast-address 192.168.10.255;
        filename "/pxelinux.0";
    }

We need to make sure our network is set up correctly. `/etc/network/interfaces` might look like:

    # This file describes the network interfaces available on your system
    # and how to activate them. For more information, see interfaces(5).
    
    # The loopback network interface
    auto lo
    iface lo inet loopback
    
    # The private network interface - hosts
    auto eth0
    iface eth0 inet static
        address 192.168.10.1
        netmask 255.255.255.0
    
    # The private network interface - firmware
    auto eth0:1
    iface eth0:1 inet static
        address 10.0.0.254
        netmask 255.255.255.0
    
    # The public network interface
    auto eth1
    iface eth1 inet dhcp

eth0:1 is used for power-cycling machines.

start the dhcp server:

    service isc-dhcp-server start

To actually boot something, you'll need to create a config file for
pxelinux under `/tftpboot/pxelinux.cfg/`. The following will boot from the local disk:

    default disk
    label disk
        LOCALBOOT 0
    
You can mount the virtio filesystem we set up via (e.g.):

    mount -t 9p -o ro,trans=virtio /etc/moc /etc/moc
