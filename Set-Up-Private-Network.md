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
  
You can see the new router created  under the Network Topology
and also even under Project -> Network -> Routers.

<img src=http://i.imgur.com/Rwaybcf.png>

### Set Router Gateway
Navigate to Project -> Network -> Routers.
Need to setup a gateway to attach router to the Public Network.  
For the new router you just created, click on "Set Gateway" under Actions box.  

<img src=http://i.imgur.com/Rwaybcf.png>

Click on Set Gateway.

### Set Internal Interface
Creating an Interface to Internal Network

Click on the new router you just created.

<img src=http://i.imgur.com/Rwaybcf.png>

Under the Interfaces -> Click on Add Interface

<img src=http://i.imgur.com/Rwaybcf.png>

Click on Add Interface

Under Routers you can see the external network listed next to the new router as follows. 

<img src=http://i.imgur.com/Rwaybcf.png>
 
### Checklist
Your Network Topology should look like the following.

<img src=http://i.imgur.com/Rwaybcf.png>

#### Launch the VM instructions
[[Launching a VM]]