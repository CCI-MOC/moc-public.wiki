## SetUp Proxy Server on your browser
### Firefox 

First, pick a local port number to act as your socks proxy port. We'll call it `$SOCKS_PORT_NUMBER`

You can refer to this online link [setup proxy on firefox](http://www.wikihow.com/Enter-Proxy-Settings-in-Firefox) or go thru the following instructions:  
Go to Firefox -> Preferences -> Advanced -> Network  
Click on Settings -> Enable Manual Proxy Config  
SOCKS HOST: “localhost” Port $SOCKS_PORT_NUMBER  //example 5000 (ensure port number is greater than 1024)

## SSH Port Forwarding to get access to the SSH-Gateway
    ssh -D $SOCKS_PORT_NUMBER $BU_USERNAME@140.247.152.200 -N  #the ssh user name would be one from Checklist point 2.
**Sample Example:**  
   ssh -D 5000 abhi@140.247.152.200 -N 

The first time you ssh in, you should receive this message (the keys should match):

    The authenticity of host '140.247.152.200 (140.247.152.200)' can't be established.
    ECDSA key fingerprint is 58:5d:2f:a4:44:d6:71:0c:5a:85:ac:96:14:1c:e4:71.

## View the OpenStack Dashboard  
Point your browser(with proxy server enabled) to http://140.247.152.207  
You should see the following screen.  

<img src=http://i.imgur.com/6MsO98m.png>

If you can see OpenStack dashboard Awesome !

## Login to OpenStack Dashboard
Use your openstack user credentials to login. (your BU username and the password you received from us)  

Once you login you should see an overview of the resources like instances(vms), CPU, RAM etc. Take some time to
just browse around.

<img src=http://i.imgur.com/ZTK0J5i.png>  

#### NEXT PAGE
[[Dashboard Overview]]