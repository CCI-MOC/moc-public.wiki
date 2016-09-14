Before you launch a VM, you must configure some security settings so that you will be able to log in via ssh.

Navigate to Project -> Compute -> Access and Security
Click on the Security Groups tab.  
You should see a ‘default’ security group.  

<img src=http://i.imgur.com/difGeQ6.png>  
 
The default security group blocks everything, so it will not allow incoming SSH connections.  We need to add a new security group that will.  If needed, you can create different security groups to use for different types of VMs used in your project.

#### Create a new Security Group
Click on "Create Security Group."  Give your new group a name, and a brief description.  In the example, we will enable SSH so we can access the VM over the network.

[[tutorial_screenshots/kilo/create_security_group.png]]

Your new group now appears in the list.  Click the "Manage Rules" button in the "Actions" column next to your new security group.

[[tutorial_screenshots/kilo/access_security_newgroup.png]]

You will see some existing rules:

[[tutorial_screenshots/kilo/security_rules_01.png]]
<!--
<img src=http://i.imgur.com/JzHIUbD.png>      
-->

Let's create a new rule to allow SSH. Click on Add Rule.

You will see there are a lot of options you can configure on this screen.  There is a built-in SSH option to make things simple.  Choose 'SSH' from the 'Rule' drop down menu and click "Add."  

[[tutorial_screenshots/kilo/add_rule.png]]

The new rule now appears in the list.

[[tutorial_screenshots/kilo/security_rules_02.png]]
<!--
#### Add a Rule to allow incoming ssh connections(22/tcp) 

Choose the Port Number as 22 

<img src=http://i.imgur.com/WnRhAy9.png>  
-->
***
 
####Next:  [[Create a Key Pair]]  
######Previous:  [[Create a Router]]  
[[Openstack Tutorial Index]]  
