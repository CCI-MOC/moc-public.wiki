## Background
You can view how your network topology looks like under Project -> Network tab -> Network Topology

For the following set up navigate to Project -> Networks

## Network Setup
Click on Create Network  
Network Name: "internal-net-name"  
Subnet:   
     Subnet Name:  "subnet-your-name"
     Network Address:  192.168.'range'.0/24  where range can be 100 or 200   
     IP version: IPV4  
     Gateway IP:  (can give an IP or it would be automatically allocated)  

Subnet Details:
     Enable DHCP # Leave other text boxes blank

## Router Setup
Router acts as a gateway for external connectivity.  
Navigate to Project -> Network drop down -> Routers

### Create Router
Click on Create Router  
Router Name: #give router name  
You can see the new router created under Routers.  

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