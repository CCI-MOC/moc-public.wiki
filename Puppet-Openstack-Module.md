# Secret Title
## Puppet/Openstack install on Mock-1 
This wiki page documents the process of setting up OpenStack using PuppetLab's OpenStack module. It is only supplement to the original documentation of the module, which can be found [here](https://github.com/stackforge/puppet-openstack), and primarily contains notes related to the specific hardware set up of the Mock-1 cloud. 

## Using Ubuntu 12.04
### Installing Puppet

### Openstack Module

## All-in-One Configuration (a test install) 
### Network Configuration
#### Networking Questions
### Block Storage
If you do not set cinder, puppet will try to configure 
### RabbitMQ
Do not set rabbit user (correctly defaults to nova user)
This breaks authentication with rabbit -- I don't know why
### apply (?) manifest
Original example in directory: puppet/modules/openstack/examples/site.pp
Primarily passes variables to module in: puppet/modules/openstack/manifests/all.pp

To configure OpenStack as describe above, use the all-in-one.pp manifest in the [puppet-manifest](https://github.com/CCI-MOC/moc-public/tree/master/puppet-manifests) folder of this git repository. 