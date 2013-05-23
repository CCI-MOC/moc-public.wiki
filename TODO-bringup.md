## immediate
* Assign fixed ip to NSF server, tftp server
* test each computer, mark down mac address, and have DHCP server assign fixed IP address to each, coordinate with BIOS IP address
* script the BIOS power cycle
* turn off graphics board in BIOS
* make extra ethernet cables
* automate configureatin of pXE with puppet

## some thinking
* figure out how to make each NIC appears as two

## Longer term
* figure out how we are going to configure stateless servers so we don't blow up ramdisk... huge install through puppet