## Start
### Installing Puppet on centos 6.4
Add the puppet labs repo on master and client

    $ rpm -ivh http://yum.puppetlabs.com/el/6/products/i386/puppetlabs-release-6-6.noarch.rpm

Install and run the Puppet Master, configure to run on startup:

    $ yum install -y puppet-server
    $ /etc/init.d/puppetmaster start
    $ puppet resource service puppetmaster ensure=running enable=true

Install rake and git on the master:

    $ yum install -y rake git

XXX:  rake is not in the repo, and is not installed.  It has not yet been a problem, though

Install puppet in the client:

    $ sed -i 's/enabled=1/enabled=0/g' /etc/yum.repos.d/puppetlabs.repo
    $ yum install -y puppet --enablerepo=puppetlabs*

On the puppet master open port 8140 for signing certs:

    $ iptables -I INPUT -s <CLIENT-IP> -m tcp -p tcp --dport 8140 -j ACCEPT

__TODO__ open ports for all puppet-clients !!

When editing /etc/puppet/puppet.conf on the client, change <CONTROLLER_HOSTNAME> to moc-puppet-master.bu.edu or whatever else the puppet master is called

Ensure that /etc/hosts on the client includes 127.0.1.1 moc-puppet-client and a line with the ip and alias for moc-puppet-master.bu.edu and moc-puppet-master:

    127.0.1.1       moc-puppet-client
    192.168.3.74	moc-puppet-master.bu.edu	moc-puppet-master

Similarly ensure that /etc/hosts on the master includes

    127.0.1.1      moc-puppet-master



-----------

We started with two kickstart-clean boxes: 8, 10.

Add the puppet labs repo on master and client

    $ rpm -ivh http://yum.puppetlabs.com/el/6/products/i386/puppetlabs-release-6-6.noarch.rpm

Install and run the Puppet Master, rake, and git. Run the Puppet Master, and configure it to run on startup:

    $ yum install -y puppet-server rake git
    $ /etc/init.d/puppetmaster start
    $ puppet resource service puppetmaster ensure=running enable=true

Install puppet on the client:

    $ sed -i 's/enabled=1/enabled=0/g' /etc/yum.repos.d/puppetlabs.repo
    $ yum install -y puppet --enablerepo=puppetlabs*

W ensured that port 8140 is open for signing certs, but still DID have to run the following iptables command

    $ iptables -I INPUT -s <clientIP> -m tcp -p tcp --dport 8140 -j ACCEPT

In /etc/hosts on both machines we added 127.0.1.1 as their respective hostnames. On the client we also added the ip and hostname of the master

We edited /etc/puppet/puppet.conf on BOTH client and master, adding the following lines under the agent section:

    server=<puppet-master-hostname>
    report=true
    pluginsync=true

Make sure /not/ to use a FQDN in /etc/hosts or /etc/puppet/puppet.conf

On the client, we ran

    puppet agent --test --waitforcert 20

to send a cert to the master and wait 20 seconds to pull a response.  Then on the master, we ran 'puppet cert list' to find the cert needing a signature, and signed it with

    puppet cert sign <hostname of client>

The puppet master-client connection is now complete and	we're ready for installation of OpenStack.


We stated by installing the puppetlabs/openstack module on the master.

    puppet module install puppetlabs/openstack

Copied /etc/puppet/modules/openstack/tests/site.pp to /etc/puppet/manifests/site.pp, (final version of this will be uploaded), and deployed the install using

    puppet agent -t --certname <controller-hostname>
    puppet agent -t --certname <compute-hostname>

Errors we ran into and fixed:
  - Running "puppet agent -t" on the master
    - Error: Failed to apply catalog: getaddrinfo: Name or service not known
    - Had to edit master's puppet.conf to include who the master is. This is fixed above
  - Running "puppet agent -t --certname moc-node-8" 
    - Error: Could not retrieve catalog from remote server: Error 400 on SERVER: Invalid parameter export_resources at /etc/puppet/manifests/site.pp:86 on node moc-node-8
      - Apparently export_resources isn't a valid option? Current fix is to simply remove it
      - Should look more into
    - Error: Could not retrieve catalog from remote server: Error 400 on SERVER: Must pass secret_key to Class[Openstack::Controller] at /etc/puppet/manifests/site.pp:86 on node moc-node-8
      - The default site.pp doesn't include passing secret_key in the controller, the included site.pp has this fixed
      - Should look more into
    - Error: Failed to apply catalog: Parameter name failed on Database_user[root@]: Invalid database user root@ at /etc/puppet/modules/mysql/manifests/server/account_security.pp:13
      - Not solved yet
  
