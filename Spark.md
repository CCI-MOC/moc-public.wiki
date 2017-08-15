Oshinko - a ui for spark scheduling.

1) create a service account and add role

    oc create sa oshinko
    oc policy add-role-to-user edit -z oshinko

2) create the app vi yams:

    oc new-app -f https://raw.githubusercontent.com/radanalyticsio/oshinko-webui/master/tools/ui-template.yaml