UP: <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

0)  The initial goal is to install a minimal installation of OpenShift

    -->  The Advanced Install method was used upon the recommendation of Redhat and it is needed for the install on Kaizen

    -->  Metrics was not included as it can be installed later

    -->  Logging was not included as it can be installed later

Instructions can be found at (https://docs.openshift.com/container-platform/3.5/install_config/install/quick_install.html)

1) Core Usage -> the default is to use multiple cores on each system.

   --> this can be changed for debugging purposes via the environment variable GOMAXPROC = 1 to use just 1 core

2) A shared network must exist between master and node hosts

   --> this may limit a general instance to one project, and instances for private data to individual projects.

   --> The OpenStack subnetwork is set to 10.0.0.0/20 (IPv4) GatewayIP 10.0.0.1

   --> The OpenShift service subnetwork is set to 172.30.0.0/16

3) Virtual machines and volumes were create:

    image used: "RHEL auto subscribing"
    network used: attached to the subnet 10.0.0.0/20 (network: ShiftNetwork)

    Machine      Interanal IP    Floating IP    Attached Volume    Volume Size   mount
    shiftmaster  10.0.0.11       128.31.22.40   shiftmasterstore   400 GiB       /dev/vdb
    shiftnode1   10.0.0.10       128.31.22.38   shiftnode1store    100 GiB       /dev/vdb
    shiftnode2   10.0.0.4        127.31.22.11   shiftnode2store    100 GiB       /dev/vdb

    Note: Wait until yum finishes updating before moving on.

4) On each system ensure SELinix is enabled (this is the current default)
   
   view: /etc/selinux/config

        SELINUX = enforcing
        SELINUXTYPE=targeted   

5) on each system register with RHSM (auto subscribing is already subscribed)

        subscription-manager list --available --matches '*OpenShift*'
        subscription-manager attach --pool=[Get Pool Id from the above list of of available Pools]
        subscription-manager repos --disable="*"
        yum-config-manager --disable \*
        subscription-manager repos \
                 --enable="rhel-7-server-rpms"\
                 --enable="rhel-7-server-extras-rpms"\
                 --enable="rhel-7-server-ose-3.0-rpms"\
                 --enable="rhel-7-fast-datapath-rpms"

6) install the following set of packages:

        yum install wget git net-tools bind-utils iptables-services bridge-utils bash-completion
        yum install gcc python-virtualenv
        yum update
        yum install atomic-openshift-utils
        yum install atomic-openshift-excluder atomic-openshift-docker-excluder

        Note: if the last yum fails, redo the subscription-manager repos from 5 and the yum update.
              when yum update succeeds, the last yum instruction tends to succeed.
 
              if yum will sometime wait due to the auto subscribing using yum to update the system

7) Install Docker:

        yum install docker

8) Add --insecure-registry [subnet] to the options parameter
        -------  /etc/sysconfig/docker   -----
        ...
        OPTIONS='--selinux-enabled --insecure-registry 172.30.0.0/16'
        ...
        ----
        vi /etc/sysconfig/docker

        note: this would be nice to add but causes an error when docker is restarted.
            also add the --log-opt as in:

            OPTIONS='--selinux-enabled --log-driver=journald --signature-verification=false 
                     --insecure-registry 172.30.0.0/16 --log-opt max-size=5M --log-opt max-file=7'

            --log-opt max-size=???  sets the maximum size of the log
            --log-opt max-file=???  sets the maximum time to keep the file in days

            however when I tried starting docker with these 2 items set, docker alway failed.

9) setup storage for containers
    options:
        Option A) Use an additional block device
        Option B) Use an existing, specified volume group
        Option C) Use the remaining free space from the volume group where your root file is located

    For either A or B (uses the volumes created in step 3), On each system:

        vi /etc/sysconfig/docker
        
        The file only needs these 2 lines:

            DEVS=vdb
            VG=docker-vg

        Note: the OpenShift and Redhat documentation will have DEVS=/dev/vdc, however the mount 
              point is /dev/vdb and the docker-storage-setup script will give an error saying 
              '/dev//dev/vdb does not exist', so just use vdb.

        run:
     
            docker-storage-setup

10) Check if docker is running:
    systemctl is-active docker

    returns: unknown

11) start docker
    systemctl enable docker
    systemctl start docker

12) Confirm that docker is active on all servers:
    systemctl is-active docker

    should return: active

13) Ensure host Access

    on the master, generate keys for both cloud-user and root with ssh-keygen

    Add keys to /root/.ssh/authorized_keys and to /home/cloud-user/.ssh/authorized_keys

    ssh with cloud-user and root from the master to each of the nodes and to the master to add entries
    known hosts.  This way the checking of the known hosts file doesn't need to be overridden.

14) Follow the Advanced Install for OpenShift

    On the master edit /etc/ansible/hosts file
    
        vi /etc/ansible/hosts

    File contents:

        # Create an OSEv3 group that contains the masters and nodes groups
        [OSEv3:children]
        masters
        nodes

        # Set variables common for all OSEv3 hosts
        [OSEv3:vars]
        ansible_ssh_user=cloud-user
        ansible_become=true
        debug_level=6
        deployment_type=openshift-enterprise
        # containerized=false
        os_sdn_network_plubin_name=redhat/openshift-ovs-multitenant
         
        [masters]
        10.0.0.11 openshift_hostname=10.0.0.11 openshift_public_hostname=128.31.22.40 containerized=false
    
        [nodes]
        10.0.0.11 openshift_node_labels="{'region':'Infra','zone':'default'}" openshift_schedulable=false
        10.0.0.10 openshift_node_labels="{'region':'Infra','zone':'default'}"
        10.0.0.4 openshift_node_labels="{'region':'Infra','zone':'default'}"

    run:

        ansible-playbook /usr/share/ansible/openshift-ansible/playbooks/byo/config.yml    

    Notes: 

        1) there are several values that need to be changed when the virtual machines are restarted

        2) Will need clean virtual machines after every run as the ansible scripts don't clean up after themselves

        3) Generally need to have 2 or three Infra nodes - all other nodes can be region 'Default'

        4) The master node should not be schedulable.

        5) Nodes can be reassigned a region with 'oc label node shiftnode1.moclocal region=infra --overwrite=true'

        6) Before deleting a virtual machine, run: 

                subscription-manager unregister

            To unsubscribe it from RH.