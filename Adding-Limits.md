UP: <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Reference: <https://docs.openshift.com/container-platform/3.5/admin_guide/limits.html#container-limits>

1) create a yml file describing the specific limit ranges.

* [[resource limits]]

2) create the limit range

    oc create -f <limit range yml file from 1> -n <project>

