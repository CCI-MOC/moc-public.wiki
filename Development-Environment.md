**MOC Development Environment**
========
For our development environment, we use the puppetlabs-openstack package to deploy our development environment, along with vagrant and libvirt to manage the virtual machines.

**Steps to launch a new openstack environment: **
1. Install vagrant, libvirt, git.
#. Git pull https://github.com/CCI-MOC/puppetlabs-openstack.git
#. Navigate to puppetlabs-openstack/examples/libvirt
#. Run install_requirements.sh
#. Run firstrun.sh