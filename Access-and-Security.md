Navigate to Project -> Compute -> Access and Security

#### Security Groups
Navigate to Security Groups tab.  
You should see a ‘default’ security group existing.  

<img src=http://i.imgur.com/difGeQ6.png>  
 
#### Manage Rules
Click on Manage Rules under the Actions tab.
You would be able to see some existing rules like the following.

<img src=http://i.imgur.com/JzHIUbD.png>      

Let's create a new rule. Click on Add Rule.

#### Add a Rule to allow incoming ssh connections(22/tcp) 

Choose the Port Number as 22 

<img src=http://i.imgur.com/WnRhAy9.png>  

You should be able to see the new rule under Security Group Rules.  

#### Create Or Import a Key Pair
   Access and Security -> Key Pair tab

* Either Create a new Key Pair OR Import an existing Key Pair.(Choose only one option)
* Add the key pair to the ssh agent.

   #### Create a Key Pair

   1. Click Create Keypair.

   <img src=http://i.imgur.com/CSltnVH.png>   

   2. Respond to the prompt to download the key pair.

   <img src=http://i.imgur.com/emlemRK.png>   

   Store this key onto your local machine/laptop.  
   Lets say the key is stored in Downloads folder. Navigate to that folder 
   from terminal.
  
   Run the following command from terminal:  
   $ cp cloud.pem ~/.ssh/    #This command will copy the key you downloaded to the ssh folder.  

   Navigate to the ssh folder:
   $ cd ~/.ssh/
   Change the permissions of the file.
   $ chmod 400 <key-name>
   
   Now skip the below step and goto instructions under Adding ssh key to ssh-agent

   #### OR

   #### Import a Key Pair  
   Prerequisite ssh is installed in your system 

   <img src=http://i.imgur.com/bLNxOmy.png>  
   
   Open a terminal and follow the below instructions.
   $ cd  ~/.ssh/  
   $ ssh-keygen -t rsa -f "your-name".cloud.key 
 
   You would be prompted for passphrase  # Remember this (Important).  
   This creates two files:  
   cloud.key //private key - don’t share this with anyone  
   cloud.key.pub  // this is your public key    

   On your terminal:  
   $ pbcopy < ~/.ssh/"public-key"  #copies the contents of public key to clipboard 
    
   Paste the content in the "Public Key" text box.  
   Also give a name in the "Key Pair Name" Box.       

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
     