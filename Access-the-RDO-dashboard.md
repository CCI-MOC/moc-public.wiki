## SetUp Proxy Server on your browser
### Firefox 

Goto Firefox -> Preferences -> Advanced -> Network  
Click on Settings -> Enable Manual Proxy Config  
SOCKS HOST: “localhost” Port <port-number>  //ensure port number is greater than 1024 and this would be used for port forwarding

## SSH Port Forwarding to get access to the SSH-Gateway
  ssh -D "port-number" "ssh user-login"@140.247.152.200  #the ssh user name would be one from Checklist point 2.

## View the RDO Dashboard  
Point your browser(with proxy server enabled) to http://140.247.152.207  
If you can see Red Hat's OpenStack dashboard Awesome !

## Login to RDO Dashboard
Use your openstack user credentials to login.





### NEXT
[[Launch the VM]]
  
### Setup Instructions
[[EC500 Instructions]]
