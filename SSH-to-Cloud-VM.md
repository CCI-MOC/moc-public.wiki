Before trying to access instances from the outside world, you need to make sure you have followed these steps:

* You followed the instruction in [[Create a Key Pair]] to set up a public ssh key.
* Your public ssh-key was selected (in the Access and Security tab) while [launching the instance](https://github.com/CCI-MOC/moc-public/wiki/Launch-a-VM).
* [[Assign a Floating IP]] to the instance in order to access it from outside world.
* Make sure you have added rules in the [[Security Groups]] to allow ssh to the instance.

Make note of the floating IP you have associated to your instance.

[[tutorial_screenshots/floatingip_is_associated.png]]

In our example, the IP is 129.10.3.66.

Default images for all the base images are:

* all Ubuntu images: ubuntu
* all CentOS images: centos
* all RHEL images: cloud-user

Our example VM was launched with the RHEL7.1 base image, the user we need is 'cloud-user'.  

Open a Terminal window and type:

      $ ssh cloud-user@129.10.3.66

Since you have never connected to this VM before, you will be asked if you are sure you want to connect.  Type `yes`. 

[[tutorial_screenshots/ssh_to_vm.png]]

Note that if you haven't added your key to ssh-agent, you may need to specify the private key file, like this:

      $ ssh -i ~/.ssh/cloud_key.pem cloud-user@129.10.3.66

If you have problems with the SSH step, this page lists solutions to some common problems: [[Troubleshooting SSH Login]]

***

You have now reached the end of the tutorial! Good work!

######Previous:  [[Assign a Floating IP]]  
[[Openstack Tutorial Index]] 