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

