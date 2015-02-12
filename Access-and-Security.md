Goto Dashboard -> Project -> Access and Security

## Security Groups
You should see a ‘default’ security group existing.  
Click on Manage Rules // you might see some existing rules.  
#### Add a Rule to allow incoming ssh connections(22/tcp)  
Options:  
     Rule: Custom TCP Rule  
     Direction: Ingress (Allow incoming network traffic from outside)     
     Open Port: Port  
     Port: 22  
     Remote: CIDR  
     CIDR:   0.0.0.0/0  

#### Add a Rule to allow incoming ICMP connections:
Options:  
    Rule: Custom ICMP  
    Direction: Ingress  
    Type:   -1  
    Code:  -1  
    Remote: CIDR  
    CIDR: 0.0.0.0/0 

## Create Or Import a Key Pair
   Access and Security -> Key Pair tab

* Either Create a new Key Pair OR Import an existing Key Pair.
* Add the key pair to the ssh agent.


    #### Create a Key Pair
    1. Click Create Keypair.
    2. In the Create Keypair dialog box, enter a name for your key pair, and click Create Keypair.
    3. Respond to the prompt to download the key pair.  


OR

    #### Import a Key Pair
    Prerequisite ssh is installed in your system

        $ cd  ~/.ssh/  
        $ ssh-keygen -t rsa -f "your-name".cloud.key 
 
    You would be prompted for passphrase  # Remember this (Important).  
    This creates two files:  
    cloud.key //private key - don’t share this with anyone  
    cloud.key.pub  // this is your public key    

    On your terminal:  
    $ pbcopy < ~/.ssh/"public-key"  #copies the contents of public key to clipboard     
    Paste the content in the "Public Key" text box.     

#### Adding ssh key to ssh-agent
Start ssh-agent in background  
$ eval “$(ssh-agent  -s)"  
Agent pid 5966  
$ ssh-add ~/.ssh/"new-key"  #the private key  

## Allocate Floating IP's to Project
Floating IPs allow instances to talk to external host or access  to the instances from an external network. Floating IPs can be  allocated to a project before or after launching an instance.

Goto Project -> Access and Security -> Floating IPs tab  
1. Click on "Allocate IP to Project" button.  
2. Under Pool list choose the external network , in my case it is Pubnet1.  
3. Click on Allocate IP below the Project Quotas.  

### Launch VM instructions
[[Launch the VM]]
     