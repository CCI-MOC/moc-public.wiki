1) Are the nodes running:

        oc get nodes

2) Are the hostsubnets up:

        oc get hostsubnets

3) In project default:

        oc -n default get nodes

   Should list:

        >oc get pods
        NAME                       READY     STATUS    RESTARTS   AGE
        docker-registry-1-xv1m9    1/1       Running   0          1h
        registry-console-1-9p5gc   1/1       Running   0          1h
        router-1-deploy            0/1       Error     0          1h

    Sometimes the registry or router don't deploy, to redeploy the router:

        oc -n default rollout latest router

    After redeploying the router:

        >oc get pods
        NAME                       READY     STATUS    RESTARTS   AGE
        docker-registry-1-xv1m9    1/1       Running   0          1h
        registry-console-1-9p5gc   1/1       Running   0          1h
        router-1-deploy            0/1       Error     0          1h
        router-2-56d1h             0/1       Pending   0          4m
        router-2-deploy            1/1       Running   0          4m
        router-2-s012f             1/1       Running   0          4m
        router-2-sb1cb             1/1       Running   0          4m
        router-2-wj8hm             0/1       Pending   0          4m

    To redeploy the registry:

        oc -n default rollout latest docker-registry

