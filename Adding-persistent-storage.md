UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Ref:
1) More General <>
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
        volumeID: "[volumnID from Horizon]"

2. Create the volume from that file: 
    oc create -f cinder-pv.yaml
        Output:
            persistentvolume "pv0001" created
