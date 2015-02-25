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

### Cirros VM
For a Cirros VM you can look at the log file which states the cirros username and pwd. 
TO access the log file navigate to Instances -> Click on VM Instance Name  
You can see the Log tab.

2. On a new terminal:  

    $ ssh "vm-name"@localhost -p 2222   
 
where in this example vm-name is “cirros".
You will be prompted for the pwd.

     $ cirros@localhost's password: “type in the pwd"  
  
 "> " //if you see this prompt you have successfully logged into the VM on MOC cluster from your local machine.

#### Back to Main Instructions:  
[[EC500-Instructions]]  