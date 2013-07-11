## Start
### Installing Puppet on centos 6.4

We started with two kickstart-clean boxes: 8, 10.

Add the puppet labs, RDO, and EPEL repos on master and client, using the following command and two other similar ones.

    $ rpm -ivh http://yum.puppetlabs.com/el/6/products/i386/puppetlabs-release-6-6.noarch.rpm
    $ yum install -y http://rdo.fedorapeople.org/openstack/openstack-grizzly/rdo-release-grizzly.rpm
    $ rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm

Install and run the Puppet Master, rake, and git. Run the Puppet Master, and configure it to run on startup:

    $ yum install -y puppet-server rake git
    $ /etc/init.d/puppetmaster start
    $ puppet resource service puppetmaster ensure=running enable=true

NOTE: this step does not correctly install rake. It is not in the repo and is not currently installed, however hasn't been a problem yet.

Install puppet on the client:

    $ sed -i 's/enabled=1/enabled=0/g' /etc/yum.repos.d/puppetlabs.repo
    $ yum install -y puppet --enablerepo=puppetlabs*

We ensured that port 8140, but still DID have to run the following iptables command to ensure the port was open for signing certs

    $ iptables -I INPUT -s <clientIP> -m tcp -p tcp --dport 8140 -j ACCEPT

In /etc/hosts on both machines we added 127.0.1.1 as their respective hostnames. On the client we also added the ip and hostname of the master

We edited /etc/puppet/puppet.conf on BOTH client and master, adding the following lines to the agent section:

    server=<puppet-master-hostname>
    report=true
    pluginsync=true

Make sure /not/ to use a FQDN in /etc/hosts or /etc/puppet/puppet.conf

On the client, we ran

    $ puppet agent --test --waitforcert 20

to send a cert to the master and wait 20 seconds to pull a response.  Then on the master, we ran 'puppet cert list' to find the cert needing a signature, and signed it with

    $ puppet cert sign <hostname of client>

The puppet master-client connection is now complete and	we're ready for installation of OpenStack.


### Installing Openstack

We stated by installing the puppetlabs/openstack module on the master.

    $ puppet module install puppetlabs/openstack

Copied /etc/puppet/modules/openstack/tests/site.pp to /etc/puppet/manifests/site.pp. We edited this file to our system's configuration (final version of this will be uploaded), and deployed the install by running the following on the master:

    $ puppet agent -t --certname <controller-hostname>
    $ puppet agent -t --certname <compute-hostname>


### Errors we've encountered

  - Running "puppet agent -t" on the master or client
    - Error: Failed to apply catalog: getaddrinfo: Name or service not known
      - Had to edit master's puppet.conf to include who the master is. This is fixed above
    - Lots of cert errors: specifically master not seeing / responding to client cert request, but generate says that the client has an unsigned cert waiting
      - This is just SSL problems, the solution is just destroy and remake all offending files
      - Try to sign all certs. Clear all certs. Remove "/var/lib/puppet/ssl/" on both master and client. Restart puppetmaster service. Should work from there.
  - Running "puppet agent -t --certname moc-node-8" 
    - Error: Could not retrieve catalog from remote server: Error 400 on SERVER: Invalid parameter export_resources at /etc/puppet/manifests/site.pp:86 on node moc-node-8
      - Apparently export_resources isn't a valid option? Current fix is to simply remove it
      - Should look more into
    - Error: Could not retrieve catalog from remote server: Error 400 on SERVER: Must pass secret_key to Class[Openstack::Controller] at /etc/puppet/manifests/site.pp:86 on node moc-node-8
      - The default site.pp doesn't include passing secret_key in the controller, the included site.pp has this fixed
      - Should look more into
    - Error: Failed to apply catalog: Parameter name failed on Database_user[root@]: Invalid database user root@ at /etc/puppet/modules/mysql/manifests/server/account_security.pp:13
      - Not solved yet
      - We have a perhaps partial workaround, which is to eliminate the two lines near the beginning of the file that contain {::fqdn}.  George suspects that this may be because we are not setting fqdn anywhere, and that perhaps we should be.