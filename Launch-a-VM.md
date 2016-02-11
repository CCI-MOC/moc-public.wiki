##Background

To start a VM, we will need a base image.  MOC has made several Public images available to users.  At the moment, these are the only approved images for use.

## Launch an Instance
Navigate: Project -> Compute -> Images.  Make sure you are on the Public tab.

[[tutorial_screenshots/base_images_public.png]]

Click Launch Instance next to the public image of your choice.  In the example, we chose RHEL7.1.  

**Important:** There are multiple tabs along the top of the the pop up window! Make sure you review all  
 of them as per instructions before clicking on Launch! Otherwise, your launched VM may be inaccessible.
  
######Details 
Give your instance a name.

Choose m1.small from the 'Flavor' dropdown.  The default m1.tiny flavor is too small for the base images which are available.  m1.small has enough resources for most purposes, so you should choose that unless you explicitly need more.  

**Note: Do not use any of the 'BigData' flavors; those are only for a specific research project.  

Double check that "Boot from image" is selected.
<!--
<img src=http://i.imgur.com/l7Iw8nN.png> 
-->
[[tutorial_screenshots/launch_details.png]]

######Access and Security:
Click to the next tab, and select the key pair you want to use with this VM.  

Make sure to check the box next to the security group where you enabled SSH.
<!-- <img src=http://i.imgur.com/FV0ACVj.png> 
-->
[[tutorial_screenshots/launch_security.png]]

######Networking:
Make sure the Private Network you just created is under Selected Networks.  If not, you can drag and drop it from Available Networks.

<!--
<img src=http://i.imgur.com/nGUk8Qv.png> 
-->
[[tutorial_screenshots/launch_networks.png]]
######Post-Creation and Advanced Options tabs
Ignore these two tabs.

You are now ready to launch your VM - go ahead and click "Launch"!

On a successful launch you would be redirected to Compute -> Instances tab  
and can see the VM spawning.  

<img src=http://i.imgur.com/h2V5EnF.png>

Once your VM is successfully running you can see the **Power State** changes from
"No State" to "running".  

<img src=http://i.imgur.com/dgWGdyy.png>  

Good Job!

***

####Next: [[Associate a Floating IP]]
#####Previous: [[Create a Key Pair]]
[[Openstack Tutorial Index]]