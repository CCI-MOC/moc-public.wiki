UP<>

reference: <https://docs.openshift.com/container-platform/3.5/install_config/aggregate_logging_sizing.html>

0) disable logging:

        ansible-playbook \
            /usr/share/ansible/openshift-ansible/playbooks/byo/openshift-cluster/openshift-logging.yml \
            -e openshift_logging_install_logging=False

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
        openshift_logging_kibana_ops_hostname=kibana-ops.apps.osh.massopen.cloud
        openshift_logging_kibana_replica_count=0
        openshift_logging_es_cluster_size=3
        openshift_logging_namespace=logging
        openshift_logging_es_pvc_prefix=logging-es-

4) Setting up elastic search with privileged account and persistent storage: 

        oc adm policy add-scc-to-user privileged system:serviceaccount:logging:aggregated-logging-elasticsearch

        oc scale dc/logging-es-4o9ou402 --replicas=0
        oc patch dc/logging-es-4o9ou402 -p '{"spec":{"template":{"spec":{"containers":[{\ 
             "name":"elasticsearch","securityContext":{"privileged": true}}]}}}}'

        