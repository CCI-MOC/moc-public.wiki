UP: <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

Reference: <https://docs.openshift.com/container-platform/3.5/admin_guide/limits.html#container-limits>

1) create a yml file describing the specific limit ranges.

* [[resource limits]]

2) create the limit range

    oc create -f <limit range yml file from 1> -n <project>

3) view limits:

    oc get limits -n <project>

4) describe the limit ranges:

    oc describe limit resource-limits -n <project>

5) delete limits

    oc delete limit <limit name>