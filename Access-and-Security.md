Before you can launch a VM, you must configure the security settings and add a public key so that you will be able to log in.

Navigate to Project -> Compute -> Access and Security

#### Security Groups
Navigate to Security Groups tab.  
You should see a ‘default’ security group.  

<img src=http://i.imgur.com/difGeQ6.png>  
 
The default security group blocks everything, so it will not allow incoming SSH connections.  We need to add a new security group.  If needed, you can create multiple security groups to use for different types of VMs.

#### Create a new Security Group
Click on "Create Security Group."  Give your new group a name, and a brief description.  In the example, we will enable SSH so we can access the VM over the network.

[[tutorial_screenshots/create_security_group.png]]

Your new group now appears in the list.  Click the red "Manage Rules" button in the "Actions" column next to your new security group.

[[tutorial_screenshots/access_security_newgroup.png]]

You will see some existing rules:

<!--
<img src=http://i.imgur.com/JzHIUbD.png>      
-->

Let's create a new rule to allow SSH. Click on Add Rule.

You will see there are a lot of options you can configure on this screen.  There is a built-in SSH option to make things simple.  Choose 'SSH' from the 'Rule' drop down menu and click "Add."  

[[tutorial_screenshots/add_rule.png]]

The new rule now appears in the list.

[[tutorial_screenshots/security_rules_02.png]]


<!--
#### Add a Rule to allow incoming ssh connections(22/tcp) 

Choose the Port Number as 22 

<img src=http://i.imgur.com/WnRhAy9.png>  
-->

#### Add a Key Pair
For security, the VM images have password authentication disabled by default, so you will need to use an SSH key pair to log in.

Click Access and Security, then click the Key Pairs tab which appears below it.

#### Import a Key Pair  
Prerequisite: ssh is installed in your system

You can create a key pair on your local machine, then upload the public key to the cloud.  This is the recommended method.

   <img src=http://i.imgur.com/bLNxOmy.png>  
   
Open a terminal and type the following commands (in the example, we have named the key cloud.key, but you can name it anything you want):
   
   $ cd ~/.ssh
   $ ssh-keygen -t rsa -f cloud.key -C "your_name@your_computer" 

The -C (comment) field is not required, but it is useful to quickly identify different public keys.  For example, if Laura has both a laptop and a desktop computer that she will, she might use -C "Laura@laptop" to label the key she generates on the laptop, and -C "Laura@desktop" for the desktop.
 
You will be prompted to create a passphrase for the key.  
**IMPORTANT:** Do not forget the passphrase! If you do, you will be unable to use your key.

Two files will be created:
   cloud.key //private key - don’t share this with anyone, and never uploaded it to a VM
   cloud.key.pub  // this is your public key    

On your terminal:  
   $ pbcopy < ~/.ssh/"public-key"  #copies the contents of public key to clipboard 
    
Go back to the Openstack Dashboard, where you should still be on the Key Pairs tab
(If not, find it under Project -> Compute -> Access and Security --> Key Pairs)

Choose "Import Key Pair"

Paste the public key that you just copied in the "Public Key" text box.  
Give the key a name in the "Key Pair Name" Box.   
Click "Import Key Pair".  You will see your key pair appear.   

    
#### Create a Key Pair

If you are having trouble creating a key pair with the instructions above, the Openstack dashboard can make one for you.

Click "Create a Key Pair", and enter a name for the key pair.

   <img src=http://i.imgur.com/CSltnVH.png>   

You will be prompted to download a .pem file containing your private key.  (In the example, we have named the key 'cloud.pem', but you can name it anything.)  Save this file to your hard drive, for example in your Downloads folder.

   <img src=http://i.imgur.com/emlemRK.png>   

Store this key inside the .ssh folder on your local machine/laptop, using the following steps: 
    
     $ cd ~/Downloads          # Navigate to the folder where you saved the .pem file
     $ mv cloud.pem ~/.ssh/    # This command will copy the key you downloaded to your .ssh folder.  
     $ cd ~/.ssh               # Navigate to your .ssh folder
     $ chmod 400 cloud.pem     # Change the permissions of the file
  

#### Adding the key to an ssh-agent

One more step is necessary to fully enable the key.  If you have more than one VM instance, probably only one will have a publicly accessible IP address, so you will need to SSH to one, then from there to other ones.  

In order to make this work without putting your private key anywhere else but your own computer, you must add the key to ssh-agent and 'forward' it during the SSH command.

First, add the key to your ssh agent:
     $ cd ~/.ssh
     $ ssh-add cloud.pem

Check that it is added with the command
     $ ssh-add -l
     2048 SHA256:D0DLuODzs15j2OaZnA8I52aEeY3exRT2PCsUyAXgI24 /Users/kamfonik/.ssh/cloud.pem (RSA)

To forward the key, you will use the -A flag with the ssh command, for example:
     $ ssh -A user@192.168.100.2

Depending on your system, you might have to repeat these steps after you reboot or log out of your computer.  You can always check if your ssh key is added by running the command:

     $ssh-add -l

You should see an output like this:

     2048 SHA256:2Egmra5qXWAatjqLjYd/9xreBb2k/DbJAHQovpaeR2U cloud.pem (RSA)

which means your key is added.

<!--
#### Adding ssh key to ssh-agent

The following commands will be executed on your local machine/laptop preferably having 
Linux flavor.
On your terminal start ssh-agent:     
$ eval "$(ssh-agent  -s)"  
Agent pid 5966  
$ ssh-add ~/.ssh/"new-key"  #the private key  

## Allocate Floating IP's to Project
Floating IPs allow virtual machine instances to be accessed from outside of the openstack network. Floating IPs can be allocated to a project before or after launching an instance.

Your project is assigned one floating IP. You need to allocate the IP to your Project.

Goto Project -> Access and Security -> Floating IPs tab
 
<img src=http://i.imgur.com/VvaAa0l.png>
  
Click on "Allocate IP to Project" button.  

<img src=http://i.imgur.com/yapQW8B.png>  

Click on Allocate IP below the Project Quotas. 

You can see the new Floating IP assigned to your Project under Floating IP's tab.

<img src=http://i.imgur.com/oRs9O7o.png>   
-->
### Launch VM instructions
[[Launching a VM]]
     