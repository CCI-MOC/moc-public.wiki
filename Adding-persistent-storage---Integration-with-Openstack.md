UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Ref:
1) More General <https://docs.openshift.com/container-platform/3.5/install_config/persistent_storage/index.html>
   For setting open stack user/passord/... <https://docs.openshift.com/container-platform/3.5/install_config/configuring_openstack.html#install-config-configuring-openstack>

2) Using Cinder <https://docs.openshift.com/container-platform/3.5/install_config/persistent_storage/persistent_storage_cinder.html#install-config-persistent-storage-persistent-storage-cinder>


1. Create storageclass (that is set as the default storageclass) for cinder
  vi cinder-storageclass.yaml; oc create -f cinder-storageclass.yaml

        kind: StorageClass
        apiVersion: storage.k8s.io/v1beta1
        metadata:
          name: cinder-storageclass
          annotations:
            storageclass.beta.kubernetes.io/is-default-class: "true"
        provisioner: kubernetes.io/cinder
        parameters:
          type: fast
          availability: nova

2. Create the storageclass from that file: 
    oc create -f cinder-storageclass.yaml

Note: This is not a containerized installation, therefore, we use cloud.conf in the /etc directory.


3. Add /etc/cloud.conf to each node (master and worker nodes)
    vi /etc/cloud.conf

        [Global]
        auth-url = 'https://engage1.massopencloud.org:5000'
        username = 'Openshift'
        password = '[password]'
        domain-id = 'default'
        tenant-id = '[project]'
        region = 'MOC-Engage1'

4.  On the master
    vi /etc/origin/master/master-config.yaml

    add the following:

        kubernetesMasterConfig:
          apiServerArguments:
            cloud-provider:
             - "openstack"
            cloud-config:
             - "/etc/cloud.conf"
          controllerArguments:
            cloud-provider:
             - "openstack"
            cloud-config:
             - "/etc/cloud.conf"

5  On each node (including the master)
    vi /etc/origin/node/node-config.yaml
    add the following:

        nodeName: [needs to be the system name (name of Openstack VM) (seems to be the current default)]
        kubeletArguments:
          cloud-provider:
             - "openstack"
          cloud-config:
             - "/etc/cloud.conf"

6. One each node (including the master)

        systemctl stop atomic-openshift-node
        ovs-ofctl del-flows br0 -O OpenFlow13
        systemctl start atomic-openshift-node