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
For accessing the instances from outside world, you need to make sure you have followed these steps:-
* Your public ssh-key selected (in access and security section) while launching the instance so that you can use it to ssh to the instance.
* Assign floating-ip to the instance in order to access it from outside world.
* Make sure you have added rules in the security-groups to allow ssh to the instance.

Sample reference video: https://www.youtube.com/watch?v=ZjdrVHPjltI

Check out the floating IP you have associated to your instance.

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

***

You have reached the end of the tutorial! Good work!
######Previous:  [[Assign a Floating IP]]  
[[Openstack Tutorial Index]] 