FAQ for OpenStack instance e.g. why network on my instance does not work ?

*  Q: Unable to perform "sudo yum update" on CentOS user i.e the "Colud not retrieve mirror list" error is thrown.

   A: This mostly because the DNS server is not mentioned under the Subnet details.
      * Go to Network -> Networks, Now click on the network that you setup while creating the instance. 
      * Clicking on the network name will take you to page titled "Network Overview"
      * On this page find the Subnets section and click on the "Edit Subnets" action button.
      * Click on the "Subnet Details" section of the dialog that opens.
      * Enter a DNS Name Server - 8.8.8.8
      * Save the changes.




