## Background
Lets set up ssh port forwarding. 
 
This will enable us to ssh into the new vm which you just spawned on the OpenStack cluster from your local machine.  

### SSH Tunelling Instructions

1.On a new terminal run the following command:  
  
    $ ssh -L 2222:target.machine:22 [user@]proxy.machine -N

where    
proxy.machine : ssh-gateway ip which is 140.247.152.200    
target.machine: Floating IP of VM

2.On a second terminal, you can ssh into your localhost (target.machine) using the SSH tunneling from the previous step:

    $ ssh ubuntu@localhost -p 2222

ubuntu user is the default user for ubuntu machines.

#### Cirros VM
2. On a new terminal:  

    $ ssh cirros@localhost -p 2222   
 
where in this example vm-name is “cirros".
You will be prompted for the pwd.

     $ cirros@localhost's password: "cubswin:)"  

#### Back to Main Instructions:  
[[EC500-Instructions]]  