## Controller+Compute, single machine, on hardware (GEORGE et al)


## Controller on VM, Compute on PXE booted ramdisk hardware. (VAL+ANDREW)

### Did
Created a VM with public and private nic to be the controller node. 

    $ sudo yum install -y http://rdo.fedorapeople.org/openstack/openstack-grizzly/rdo-release-grizzly-3.noarch.rpm
    $ sudo yum install -y openstack-packstack

Ran `packstack --allinone`, rebooted, edited the answer file create by `--allinone` 

* set `CONFIG_CINDER_INSTALL` and `CONFIG_SWIFT_INSTALL` to `n`
* `CONFIG_NOVA_COMPUTE_HOSTS=192.168.3.3` (the ip address of a PXE booted machine with a ramdisk)
* and, appropriately, `CONFIG_NOVA_COMPUTE_PRIVIF=eth0`
* we also set `CONFIG_NOVA_NETWORK_PRIVIF=eth1` and `CONFIG_NOVA_NETWORK_PUBIF=eth2` -- although these a nova-network variables.



### Problems