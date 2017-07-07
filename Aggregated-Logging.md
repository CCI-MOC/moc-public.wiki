UP<>

reference: <https://docs.openshift.com/container-platform/3.5/install_config/aggregate_logging_sizing.html>

1) Create project:

        oadm new-project logging --node-selector=""

    note the --node-selector="", this will distribute logging across all of the nodes in the cluster.

2) switch to the logging project:

        oc project logging

3) added the following to the /etc/ansible/hosts file:

        #aggregated logging
        openshift_logging_install_logging=True
        openshift_logging_curator_default_days=7
        openshift_logging_kibana_hostname=kibana.apps.osh.massopen.cloud
        openshift_logging_es_cluster_size=3

