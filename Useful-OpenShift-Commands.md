UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

restarts the master service:     systemctl restart atomic-openshift-master

0) log in:                        oc login -u <username>:<password>
1) list the projects:             oc projects   
2) create a project:              oadm new-project <project name> --description="<project description"
3) gets current project:          oc project
4) sets current project:          oc project <project name>
5) lists pods in current project: oc get pods
6) describe a pod:                oc describe pod <a pod name from command 5>
7) cat log from a pod:            oc logs <a pod name from command 5>

list nodes:       oc get nodes
delete a node:    oc delete <node name>