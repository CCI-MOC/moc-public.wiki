### Controller on VM, Compute on PXE booted ramdisk hardware. (VAL+ANDREW)

### Did
Created a VM with public and private nic to be the controller node. 

    $ sudo yum install -y http://rdo.fedorapeople.org/openstack/openstack-grizzly/rdo-release-grizzly-3.noarch.rpm
    $ sudo yum install -y openstack-packstack

Ran `packstack --allinone`, rebooted, edited the answer file create by `--allinone` 

* set `CONFIG_CINDER_INSTALL` and `CONFIG_SWIFT_INSTALL` to `n`
* `CONFIG_NOVA_COMPUTE_HOSTS=192.168.3.3` (the ip address of a PXE booted machine with a ramdisk)
* and, appropriately, `CONFIG_NOVA_COMPUTE_PRIVIF=eth0`
* we also set `CONFIG_NOVA_NETWORK_PRIVIF=eth1` and `CONFIG_NOVA_NETWORK_PUBIF=eth2`, although these a nova-network variables.
* we left all quantum configurations as is:
  * `CONFIG_QUANTUM_SERVER_HOST=128.197.44.248` The IP addresses of the server on which to install the Quantum server 
  * `CONFIG_QUANTUM_USE_NAMESPACES=y` Enable network namespaces for Quantum 
  * `CONFIG_QUANTUM_L3_HOSTS=128.197.44.248` A comma separated list of IP addresses on which to install Quantum L3 agent 
  * `CONFIG_QUANTUM_L3_EXT_BRIDGE=br-ex` The name of the bridge that the Quantum L3 agent will use for external traffic 
  * `CONFIG_QUANTUM_DHCP_HOSTS=128.197.44.248` A comma separated list of IP addresses on which to install Quantum DHCP plugin 
  * `CONFIG_QUANTUM_L2_PLUGIN=openvswitch` The name of the L2 plugin to be used with Quantum 
  * `CONFIG_QUANTUM_METADATA_HOSTS=128.197.44.248` A comma separated list of IP addresses on which to install Quantum metadata agent 
  * `CONFIG_QUANTUM_LB_TENANT_NETWORK_TYPE=local` The type of network to allocate for tenant networks 
  * `CONFIG_QUANTUM_LB_VLAN_RANGES=` A comma separated list of VLAN ranges for the Quantum linuxbridge plugin 
  * `CONFIG_QUANTUM_LB_INTERFACE_MAPPINGS=` A comma separated list of interface mappings for the Quantum linuxbridge plugin 
  * `CONFIG_QUANTUM_OVS_TENANT_NETWORK_TYPE=local` Type of network to allocate for tenant networks 
  * `CONFIG_QUANTUM_OVS_VLAN_RANGES=` A comma separated list of VLAN ranges for the Quantum openvswitch plugin 
  * `CONFIG_QUANTUM_OVS_BRIDGE_MAPPINGS=` A comma separated list of bridge mappings for the Quantum openvswitch plugin 

When running packstack with the edit answer file, 

### Problems