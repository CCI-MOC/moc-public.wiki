These are projects that are MOC and cloud-computing related


# [HaaS](https://github.com/CCI-MOC/haas)

* Fast Provisioning
 * Stretch-goal: TPM-attested boot loader

* Recursive. Will require modifying the following code to pass requests through:
 * Network create/delete/attach/detach (within the network drivers)
 * Node allocate/free
 * IPMI operations (reset, console)
 * Headnode operations (create, assign networks, console access)

* Web UI
 * Might require VNC support for console access, though only serial consoles supported now.

