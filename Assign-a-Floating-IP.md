## Background
By attaching a Floating IP to your instance you can ssh into your vm from local machine.

Floating IPs are a limited resource, so your project will have a quota based on its needs.  You should only assign public IPs to VMS that need them.  To get access to your other VMs, ssh from outside to a VM with a floating IP, then ssh over your private network.  (Make sure you are using key forwarding as described in [[Create a Key Pair]].)

## Allocate a Floating IP
Navigate to Project -> Compute Panel -> Instances

Next to Instance Name -> Click on More(far right) -> Choose Associate Floating IP

<img src=http://i.imgur.com/5r35czO.png> 

Choose an IP address from the drop down list.

<img src=http://i.imgur.com/LetZZsc.png>

Click on Associate.

You can see the floating IP listed under IP Address field.

<img src=http://i.imgur.com/8ndirMe.png>


## Disassociate a Floating IP 

You may need to disassociate a Floating IP from an instance which no longer needs it, so you can assign it to one that does.

Navigate to Project-->Compute-->Instances

Find the instance you want to remove the IP from in the list.  Click the red "Disassociate Floating IP" to the right.

This IP will be disassociated from the instance, but it will still remain allocated to your project.

## Release a Floating IP

You may discover that your project does not need all the floating IPs that are allocated to it - perhaps at one time you used two, but now you only need one.  If this is the case, you should release the floating IP back to the pool so that other people can use it.

***

####Next:  [[SSH to Cloud VM]]  
######Previous:  [[Launch a VM]]  
[[Openstack Tutorial Index]] 