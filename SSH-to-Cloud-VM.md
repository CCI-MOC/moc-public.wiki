<!--## Background
Lets set up ssh port forwarding. 
 
This will enable us to ssh into the new vm which you just spawned on the OpenStack cluster from your local machine.  

### SSH Tunelling Instructions

1.On a new terminal run the following command:  
  
    $ ssh -L 2222:target.machine:22 [user@]proxy.machine -N

where    
proxy.machine : ssh-gateway ip which is 140.247.152.200    
target.machine: Floating IP of VM

2.On a second terminal, you can ssh into your localhost (target.machine) using the SSH tunneling from the previous step:
-->
Openning an ssh connection to your VM is easy. Check out the public IP of the VM you created.

![](http://ataturk.github.io/tutorial/InstancesScreen.png)

#### Ubuntu VM
<!-- ssh ubuntu@localhost -p 2222-->
    $ ssh ubuntu@<IP_ADDRESS>
ubuntu user is the default user for ubuntu machines.
<!--
#### Cirros VM

    $ ssh cirros@localhost -p 2222   
    $ cirros@localhost's password: "cubswin:)"  
-->
#### CentOS VM
<!-- ssh centos@localhost -p 2222-->
    $ ssh centos@<IP_ADDRESS>

<!--
#### Red Hat Enterprise Linux VM
    $ ssh cloud-user@localhost -p 2222
-->
<!--#### Back to Main Instructions:  
[[EC500-Instructions]]  -->

#### Back to Dashboard Overview
[[Dashboard Overview]]