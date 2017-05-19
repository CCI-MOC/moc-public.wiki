UP <https://github.com/CCI-MOC/moc-public/wiki/OpenShift>

 0) restarts the master service: 
        systemctl restart atomic-openshift-master
 1) log in: 
        oc login -u <username>:<password>
 2) list the projects: 
        oc projects   
 3) create a project:              
        oadm new-project <project name> --description="<project description>"
 4) gets current project:      
        oc project
 5) sets current project:      
        oc project <project name>
 6) lists pods in current project: 
        oc get pods
 7) describe a pod:            
        oc describe pod <a pod name from command 5>
 8) cat log from a pod:        
        oc logs <a pod name from command 5>
 9) list nodes:   
        oc get nodes
10) delete a node:
        oc delete <node name>