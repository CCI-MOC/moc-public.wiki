##Background

To start a VM, we need to use some base image. We will do this from the Public images accessible to us.
Navigate: Project -> Compute -> Images -> Click on the Public tab

## Launch an Instance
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

#### Launch the VM instructions
[[Launching a VM]]