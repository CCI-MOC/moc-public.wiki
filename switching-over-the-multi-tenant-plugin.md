UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Reference: <https://docs.openshift.com/container-platform/3.5/install_config/configuring_sdn.html>

This needs to be configured on the master and the pods.

0) run the following for comparison with step 4:

        oc get netnamespace

1) on each master, change the master configuration:

        vi /etc/origin/master/master-config.yaml

   goto the networkConfig section and modify the networkPlugiName to redhat/openshift-ovs-multitenant.

   Note: the clusterNetworkCIDR, hostSubnetLength and serviceNetworkCIDR can only be set when the network is brought up, and cannot be modified later.

2) on each node (including masters) change the nod-configuration:
  
        vi /etc/origin/node/node-config.yaml

    set the networkConfig:networkPluginName: to "redhat/openshift-ovs-subnet"

3) restart masters and the nodes on each of the master/nodes:

        systemctl restart atomic-openshift-master

    or 

        systemctl restart atomic-openshift-node

4) check to see if this took by:

        oc get netnamespace
