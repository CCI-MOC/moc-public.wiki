UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Ref:
1) More General <https://docs.openshift.com/container-platform/3.5/install_config/persistent_storage/index.html>
   For setting open stack user/passord/... <https://docs.openshift.com/container-platform/3.5/install_config/configuring_openstack.html#install-config-configuring-openstack>

2) Using Cinder <https://docs.openshift.com/container-platform/3.5/install_config/persistent_storage/persistent_storage_cinder.html#install-config-persistent-storage-persistent-storage-cinder>

1. Add the file 'cinder-pv.yaml'
    vi cinder-pv.yaml

        apiVersion: "v1"
        kind: "PersistentVolume"
        metadata:
          name: "pv0001" 
        spec:
          capacity:
            storage: "[Amount allocated in gigabytes]Gi" 
          accessModes:
          - "ReadWriteOnce"
          cinder: 
            fsType: "ext3" 
            volumeID: "[volumeID from Horizon]"

2. Create the volume from that file: 
    oc create -f cinder-pv.yaml
        Output:
            persistentvolume "pv0001" created

Note: This is not a containerized installation, therefore, we use /etc/cloud.conf.


3. [causes the master to fail - don't do] Add /etc/cloud.conf to each node (master and worker nodes)
    vi /etc/cloud.conf

        [Global]
        auth-url = 'https://engage1.massopencloud.org:5000'
        username = 'Openshift'
        password = '[password]'
        domain-id = 'default'
        tenant-id = '[project]'
        region = 'MOC-Engage1'

4. [causes the master to fail - don't do] On the master
    vi /etc/origin/master/master-config.yaml

    add the following:

        kubernetesMasterConfig:
        ...
          apiServerArguments:
            cloud-provider:
             - "openstack"
            cloud-config:
             - "/etc/cloud.conf"
        ...
          controllerArguments:
            cloud-provider:
             - "openstack"
            cloud-config:
             - "/etc/cloud.conf"
        ...

5 [causes the master to fail - don't do] On each node
    vi /etc/origin/node/node-config.yaml

        ...
        nodeName: [needs to be the system name (seems to be the current default)]
        ...
        kubeletArguments:
        ...
          cloud-provider:
             - "openstack"
          cloud-config:
             - "/etc/cloud.conf"
        ...
