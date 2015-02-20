## Background
You can view how your network topology looks like under Project -> Network -> Network Topology

<img src=http://i.imgur.com/3pR0ysT.png>   

## Network Setup
Click on Create Network
  
Give a Network Name:  

<img src=http://i.imgur.com/GqESEUS.png> 

Fill in subnet info: 

You can choose whatever IP range you want, as this would be specific for your project. 

<img src=http://i.imgur.com/92xk0IQ.png> 

Enable DHCP under Subnet Details:  

<img src=http://i.imgur.com/Hz1ShP4.png> 

Click on Create.

If you go back to Network Topology you should see your virtual private network 
next to the public network.  

<img src=http://i.imgur.com/Rwaybcf.png> 

### Create Router
Router acts as a gateway for external connectivity. 
While under Network Topology page click on Create Router.  
Give Router Name: router-"project-name"  

<img src=http://i.imgur.com/lDlSD3A.png> 
  
You can see the new router created  under the Network Topology.  
and also even under Project -> Network -> Routers.

<img src=http://i.imgur.com/uqarUe9.png>

### Set Router Gateway
Navigate to Project -> Network -> Routers.

Need to setup a gateway to attach router to the Public Network.      
For the new router you just created, click on "Set Gateway" under Actions box.  
Choose the external network "pubnet1".  
  
<img src=http://i.imgur.com/BALYCGn.png>  

Click on Set Gateway.

### Set Internal Interface
Creating an Interface to Internal Network
Navigate to Project -> Network -> Routers

Click on the new router you just created , in my example "router-test".

<img src=http://i.imgur.com/j4kNfCX.png>

Under the Interfaces -> Click on Add Interface

Choose the subnet from drop down list.

<img src=http://i.imgur.com/5lu0DYh.png>

Click on Add Interface

Under Interface you can see a new entry with an IP address assigned to it. 
The status shows as "DOWN" always. This will not affect your existing setup.

<img src=http://i.imgur.com/wwmvxyt.png>
 
### Checklist
Your Network Topology should look like the following.

<img src=http://i.imgur.com/pMqWOAx.png>

#### Launch the VM instructions
[[Launching a VM]]