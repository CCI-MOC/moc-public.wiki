Here, we outline the process we used for getting ubuntu 12.04 to PXE boot, with its root filesystem on an nfs share. This article focuses primarily on client setup; a functioning dhcp/tftp/nfs server is assumed. To get started qucikly, we used [Bccd](http://bccd.net).

# Overview

We'll assume you have an existing ubuntu workstation to work with. It doesn't have to be 12.04 for this to work; we used 12.10 during development. We'll be doing the following:

1. Install ubuntu 12.04 in a chroot with debootstrap
2. Modify the chroot as necessary
3. Copy the contents of the chroot to the nfs server
4. Copy the kernel image and initrd to the tftp directory
5. Configure pxelinux to boot the new kernel and ramdisk, with apropriate parameters.

# Creating a chroot with debootstrap

Make sure debootstrap is installed:

    $ sudo apt-get install debootstrap

We'll be using `/moc` as the home of our chroot. Start by creating the directory:

    $ sudo mkdir /moc

The basic usage of debootstrap is:

    debootstrap --arch <architecture> <release> <directory> [ <mirror> ]

In our case, we'll run:

    $ sudo debootstrap --arch amd64 precise /moc http://archive.ubuntu.com/ubuntu

This should install the base system. from here, we'll need to do some configuration.

First, we modify `/etc/fstab` to look something like this:

    proc	/proc	proc	defaults	0	0
    sys         /sys	sysfs 	defaults 	0	0
    /dev/nfs	/	nfs	defaults	1	1
    none	/tmp	tmpfs		defaults	0	0
    none	/var/run	tmpfs	defaults	0	0
    none	/var/lock	tmpfs	defaults	0	0
    none	/var/tmp	tmpfs	defaults	0	0

Now we need to do a few things from within the chroot. chroot in and mount /proc:

    $ sudo chroot /moc
    # mount /proc

You'll want to set the root password:

    # passwd

We also need to compile a new kernel; the stock ubuntu kernel is missing a few things, including support for PXE booting and NFS as a root filesystem. Starting from the generic kernel, you'll need to enable the following additional options:

 - Networking Options -> Networking Support -> IP: Kernel level autoconfiguration (and the subordinate options (bootp, rarp, dhcp))
 - File Systems -> Network File Systems -> NFS Client Support
   - It probably makes sense to enable both version 3 and 4.
   - Also want "Root file system on NFS"
