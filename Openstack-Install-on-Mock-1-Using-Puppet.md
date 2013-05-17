This wiki page documents the process of setting up OpenStack using Puppet Lab's OpenStack module. It primarily contains notes related to the specific hardware set up of the Mock-1 cloud, therefore acts only as a supplement to the original documentation (found [here](https://github.com/stackforge/puppet-openstack)). 

## Using Ubuntu 12.04
### Installing Puppet
To get the most recent release of Puppet for Ubuntu Precise, do not use apt-get install. Instead, download straight from the Puppet repository:

    $ wget http://apt.puppetlabs.com/puppetlabs-release-precise.deb
    $ sudo dpkg -i puppetlabs-release-precise.deb
    $ sudo apt-get update

### Openstack Module
Install the most recent release (1.1.0) from the forge:

    $ puppet module install puppetlabs-openstack

## All-in-One Configuration (a test install) 
Used: A single desktop machine running Ubuntu 12.04 with two nics.

### Network Configuration
This configuration uses nova-network's [Flat DHCP](http://docs.openstack.org/trunk/openstack-compute/admin/content/configuring-flat-dhcp-networking.html) in multi-host mode (soon to be deprecated in favor of Quantum).
* Public Network: Set to eth1, connected to the outside world
* Private Network: Set to eth0, a nic connected to nothing. Nova-Network expects a private nic it can configure and bridge VM to. 

### Block Storage
If you do not set cinder, puppet will try to configure nova-volume. To use nova-volume, you must create a volume group named cinder-volumes, otherwise create nova-volumes.

After creating and attaching cinder storage, configure and mount. 

### RabbitMQ
Do not set rabbit user (correctly defaults to nova user)
This breaks authentication with rabbit -- I don't know why

### Run!
To begin the cascade of puppet manifests that configure your hardware with all components of Openstack, you simple need to set a collection of variables in one puppet file.  To configure OpenStack exactly as describe above, use the all-in-one.pp manifest in the [puppet-manifest](https://github.com/CCI-MOC/moc-public/tree/master/puppet-manifests) folder of this git repository.

Note:
* Original example file can be found in directory: puppet/modules/openstack/examples/site.pp
* The first class called is a module that can be found here: puppet/modules/openstack/manifests/all.pp

Now, to begin OpenStack:

    $ puppet apply all-in-one.pp --certname openstack_all

The `--certname` flag specifies the configuration of the `openstack_all` node. This file includes the configuration of only one type of node, where as the original site.pp has includes classes to configure a control node and compute node separately.  You do not have to include the `--certname` flag if the hostname of the machine is the same as `openstack_all`.