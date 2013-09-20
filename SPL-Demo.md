#as root (sudo)
cd ~moc-public/python-mocutils/scripts ./sply.py provision.db
#possible commands

#help
#shows all commands

#show all active nodes
show all
#destory vlan [name] ##delete group under vlan tag

#create vlan for demo
create vlan 108 

#create group and head node for group
create group demo vlan 108 head-node vlan-head-108

#reshow the newly created group
show all

#add nodes to group
add 8,10,12 to demo

#deploy our new virtual machines
deploy

#head nodes ip: 192.168.3.28
#the boot files are under /var/lib/tftboot/pxelinux