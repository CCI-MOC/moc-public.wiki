Not sure how these are hosted, we may be able to remove them and free up space.



From Key Pair instructions:

     <img src=http://i.imgur.com/bLNxOmy.png> 
     <img src=http://i.imgur.com/CSltnVH.png>    
     <img src=http://i.imgur.com/emlemRK.png> 

From Launch VM instructions (page formerly called Spin up VM):
      
      <img src=http://i.imgur.com/nGUk8Qv.png> 
      <img src=http://i.imgur.com/h2V5EnF.png>
      <img src=http://i.imgur.com/dgWGdyy.png>
      <img src=http://i.imgur.com/FV0ACVj.png>
      <img src=http://i.imgur.com/l7Iw8nN.png> 

From Assign Floating IP page:
      <img src=http://i.imgur.com/5r35czO.png> 
      <img src=http://i.imgur.com/LetZZsc.png>
      <img src=http://i.imgur.com/8ndirMe.png>




***
*commented out text from SSH to Cloud VM page*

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
