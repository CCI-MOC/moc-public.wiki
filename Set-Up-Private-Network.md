## Background
You can view how your network topology looks like under Project -> Network -> Network Topology

<img src=http://i.imgur.com/3pR0ysT.png>   

## Network Setup
Click on Create Network
  
Give a Network Name:  

<img src=http://i.imgur.com/GqESEUS.png> 

Fill in subnet info:  

<img src=http://i.imgur.com/92xk0IQ.png> 

Enable DHCP under Subnet Details:  

<img src=http://i.imgur.com/Hz1ShP4.png> 

Click on Create.

If you go back to Network Topology you should see your virtual private network 
next to the public network.  

<img src=http://i.imgur.com/Rwaybcf.png> 

## Router Setup
Router acts as a gateway for external connectivity.  
Navigate to Project -> Network -> Routers

### Create Router
While under Network Topology page click on Create Router.  
Router Name: router-<project-name>  
  
You can see the new router created under Routers.  

<img src=http://i.imgur.com/Rwaybcf.png>

### Set Router Gateway
Need to setup a gateway to attach router to the Public Network.  
1. For the new router you just created, click on "Set Gateway" under Actions box.  
2. Choose the external network from the drop down list.  

### Set Internal Interface
Creating an Interface to Internal Network

1. Click on the new router you just created.
2. Under the Interfaces -> Click on Add Interface
3. In the Interface window:  
       Subnet: <subnet which you created during Setup of Private Network>  
       IP Address: Optional, If this value is not set, then by default,
       the first host IP address in the subnet is used by OpenStack Networking.    
4. Click on Add Interface
  
### Checklist
1. Under Routers you can see the external network listed next to the new router.
2. Under Network Topology you can see the Router connected to the external network.
3. The router is connected to the Internal Network

#### Launch the VM instructions
[[Launching a VM]]