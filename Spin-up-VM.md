##Background

To start a VM, we will need to a base image.  MOC has made several Public images available to users.  At the moment, these are the only approved images for use.

## Launch an Instance
Navigate: Project -> Compute -> Images -> Click on the Public tab

Click on Launch next to the public image(choose Ubuntu-LTS-amd).  
"Launch" button is underneath Actions field.  

**Note:** There are multiple tabs on the pop up window! Make sure you to review all  
 of them as per instructions before clicking on Launch!
  
Fill in VM Details 
If the tiny flavor option is not applicable for the image chosen ,choose
the small flavor. 
<img src=http://i.imgur.com/l7Iw8nN.png> 

Access and Security:
If not already selected choose the key-pair name.
  
<img src=http://i.imgur.com/FV0ACVj.png> 

Networking:
Choose the Private Network name you just created.  
Just drag and drop from the Available Networks.

<img src=http://i.imgur.com/nGUk8Qv.png> 
Ignore other tabs:

Click on Launch

On a successful launch you would be redirected to Compute -> Instances tab  
and can see the VM spawning.

<img src=http://i.imgur.com/h2V5EnF.png>

Once your VM is successfully running you can see the **Power State** changes from
"No State" to "running".  

<img src=http://i.imgur.com/dgWGdyy.png>  

Good Job!

***

####Next: [[?]]
#####Previous: [[Create a Key Pair]]
[[Openstack Tutorial Index]]