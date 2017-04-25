0)  The initial goal is to install a minimal installation of OpenShift

    -->  The Advanced Install method was used upon the recommendation of Redhat and it is needed for the install on Kaizen

    -->  Metrics was not included as it can be installed later

    -->  Logging was not included as it can be installed later

Instructions can be found at (https://docs.openshift.com/container-platform/3.5/install_config/install/quick_install.html)

1) Core Usage -> the default is to use multiple cores on each system.

   --> this can be changed for debugging purposes via the environment variable GOMAXPROC = 1 to use just 1 core

2) A shared network must exist between master and node hosts

   --> this may limit a general instance to one project, and instances for private data to individual projects.

   --> The OpenStack subnetwork is set to 10.0.0.0/20 (IPv4) GatewayIP 10.0.0.1

   --> The OpenShift service subnetwork is set to 172.30.0.0/16

3) Virtual machines and volumes were create:

    image used: "RHEL auto subscribing"

    Machine      Interanal IP    Floating IP    Attached Volume    Volume Size   mount
    shiftmaster  10.0.0.11       128.31.22.40   shiftmasterstore   400 GiB       /dev/vdb
    shiftnode1   10.0.0.10       128.31.22.38   shiftnode1store    100 GiB       /dev/vdb
    shiftnode2   10.0.0.4        127.31.22.11   shiftnode2store    100 GiB       /dev/vdb

