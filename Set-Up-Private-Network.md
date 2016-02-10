### Create a Network
You can view your network topology by clicking Project, then click Network and choose Network Topology from the menu that appears.  You should see the public network which is accessible to all projects.

<!-- image out of date
<img src=http://i.imgur.com/3pR0ysT.png>   
-->
[[tutorial_screenshots/network_topology_01.png|Network Topology]]

Click the "Create Network" button on the right side of the screen, above the network topology map.  

Give your network a name:  

<!-- image out of date
<img src=http://i.imgur.com/GqESEUS.png> 
-->
[[tutorial_screenshots/create_network.png|Create Network]]

Next, click "Subnet" and set up your private network's subnet.  For your private networks, you should use IP addresses which fall within the ranges that are specifically reserved for private networks: 

10.0.0.0/8   
172.16.0.0/12   
192.168.0.0/16   

In the example below, we configure a network containing addresses 192.168.100.1 to 192.168.100.255.

(Technically, your private network will still work if you choose any IP outside these ranges, but this causes problems with connecting to IPs in the outside world - so don't do it!)

<!-- image out of date
<img src=http://i.imgur.com/92xk0IQ.png> 
-->
[[tutorial_screenshots/create_network_subnet.png|Create Subnet]]

Next, click Subnet Details.  Check the box next to Enable DHCP so that your VM instances will automatically be assigned an IP on the subnet.

In the DNS Name Servers box, type '8.8.8.8' (you may recognize this as one of Google's public name servers).

<!-- image out of date
<img src=http://i.imgur.com/Hz1ShP4.png> 
-->

[[tutorial_screenshots/create_network_details.png|Subnet Details]]

For now, leave the Allocation Pools and Host Routes boxes empty.  Click on Create.

The Network Topology should now show your virtual private network next to the public network.  

<!-- image out of date
<img src=http://i.imgur.com/Rwaybcf.png> 
-->

[[tutorial_screenshots/network_topology_02.png|Network Topology with Private Network]]

### Create Router
A router acts as a gateway for external connectivity. 

From the Network Topology page click on Create Router.  

Give your router a name that indicates what project it is attached to.

From the External Network dropdown, select the 'public' network, and click Create.

<!-- img out of date
<img src=http://i.imgur.com/lDlSD3A.png> 
-->
[[tutorial_screenshots/create_router.png|Create Router]]

You should now see the router in the Network Topology view.  (It also appears under Project->Network->Routers).

Notice that it is now connected to the public network, but not your private network.

<!-- img out of date
<img src=http://i.imgur.com/uqarUe9.png>
-->
[[tutorial_screenshots/network_topology_03.png|Network Topology with Router]]

<!-- info out of date
### Set Router Gateway
Navigate to Project -> Network -> Routers.

Need to setup a gateway to attach router to the Public Network.      
For the new router you just created, click on "Set Gateway" under Actions box.  
Choose the external network "pubnet1".  
  
<img src=http://i.imgur.com/BALYCGn.png>  

Click on Set Gateway.
-->

### Set Internal Interface on the Router
In order to route between your private network and the outside world, you must give the router an interface on your private network.  From the Network Topology view, click on the router you just created, and click 'Add Interface' on the popup that appears.

<!--img out of date
<img src=http://i.imgur.com/j4kNfCX.png>
-->
[[tutorial_screenshots/add_interface_01.png|Add Interface]]

Choose your subnet from drop down list.

<!--img out of date
<img src=http://i.imgur.com/5lu0DYh.png>
-->
[[tutorial_screenshots/add_interface_02.png|Add Interface]]

Click "Add Interface."

You will be taken to the Interface page (Project->Network->Routers->Intefaces) where you can see the new entry with an IP address assigned to it. 

The status always shows as "DOWN". Don't worry, this will not affect your existing setup.

<!--img out of date
<img src=http://i.imgur.com/wwmvxyt.png>
-->
[[tutorial_screenshots/routers-interfaces.png|Interfaces]] 

### Checklist
Your Network Topology should look like the following.

<!--img out of date
<img src=http://i.imgur.com/pMqWOAx.png>
-->
[[tutorial_screenshots/network_topology_04.png]]


***

###### TUTORIAL NAVIGATION  
**(Next)**  [[Access and Security]]  
**(Previous)**  [[Dashboard Overview]]   
[[Openstack Tutorial Index]]   