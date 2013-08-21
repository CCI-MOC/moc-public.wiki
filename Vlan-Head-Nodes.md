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
 - git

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

    subnet 192.168.10.1 netmask 255.255.255.0 {
        range 192.168.10.0 192.168.10.127;
        option broadcast-address 192.168.10.255;
        filename "/pxelinux.0";
    }

We need to make sure our network is set up correctly. `/etc/network/interfaces` might look like:

    # The loopback network interface
    auto lo
    iface lo inet loopback
    
    # Our ip address on the private network, shared with the workstations.
    auto eth0
    iface eth0 inet static
        address 192.168.10.254
        netmask 255.255.255.0
    
    # This affords us an ip address on the workstations' management subnet.
    # We need this for e.g. power cycling.
    auto eth0:1
    iface eth0:1 inet static
        address 10.0.0.254
        netmask 255.255.255.0
    
    # The public network interface
    auto eth1
    iface eth1 inet dhcp

start the dhcp server:

    service isc-dhcp-server start

To actually boot something, you'll need to create a config file for
pxelinux under `/var/lib/tftpboot/pxelinux.cfg/`. The following will boot from the local disk:

    default disk
    label disk
        LOCALBOOT 0

We use this as `/var/lib/tftpboot/pxelinux.cfg/default`, which is the config file for machines that don't have a more specific config provided.
    
You can mount the virtio filesystem we set up via (e.g.):

    mount -t 9p -o ro,trans=virtio /etc/moc /etc/moc

We have the following in /etc/fstab:

    /etc/moc /etc/moc 9p noauto,ro,trans=virtio 0 0

The `noauto` option prevents the filesystem to be  mounted during the boot process. This is a workaround for an as yet unexplained issue where the filesystem will fail to mount during boot, but mounts fine once the machine is up. we put:

    mount /etc/moc

At the beginning of `/etc/rc.local` to achieve the same effect.

To get the various scripts we need onto the headnode, we can do:

    git clone git://github.com/CCI-MOC/moc-public
    cd moc-public/python-mocutils
    python setup.py build && sudo python setup.py install

This includes things like power_cycle, linky.py, etc.

## HTTP Server

We have an http server running on our head nodes as well, for two reasons:

1. We want to use kickstart to do centos installs, and it can't grab the ks.cfg file from tftp
2. We need a way for the installer to notify the head node that the installation is complete, so that the next time the machine boots, pxelinux will chainload to the disk, rather than start another install.

To this end, we configure our server as follows:

 - our document root is `/var/lib/tftpboot`.
 - We have a cgi script ready to handle notifications from the installer.

We're currently using nginx as our web server, though there isn't a particular reason for that. the bulk of our configuration is in `/etc/nginx/sites-enabled/tftp`, which looks like:


# TODO:

explain:
 - http server config
 - boot-default.py
 - kickstarting centos
 - puppet
 - iptables setup