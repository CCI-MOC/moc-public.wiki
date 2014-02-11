**Current track:** Leading to v1.0, we will incrementally be scoping/updating the appropriate openstack components in order to reach our v1.0 goals.
  
# v0.1 (current)
* Examine whether a single neutron can support multiple nova instances. (Ian & Shiran)
 * If so, then a user can likely have multiple nova's within a single project.
 * If not, then v1.0 will have the restriction that a single project can only use one nova instance
* Implement multiple instances of services within keystone. Also provide a GUI, either with the marketplace UI or horizon. (Jon)
* Implement multiple nova instances (Abhishek & Jason)

Still todo before v1.0:
* swift
* cinder
* glance
* (others?)

# v1.0
**Goals:**
* To have multiple instances of every service running except keystone and possibly neutron
 * We will not have fixed the single-token-used-for-everything issue or implemented proper federation, so the MOC will need to be trusted for all authentication. Some degree of trust will also have to be placed in the services to act honorably.
* A UI that incorporates these changes (horizon and/or marketplace UI)
* Restriction: only datacenter-wide neutron

# v2.0 (and beyond)
* "private" neutrons that can operate on just one nova instance.
 * For example, if a compute cluster has infiniband, being able to do neutron over that could be restricted to just those systems.
 * Bridging to the datacenter-wide/pan-nova neutron instance could be done via routers/gateways.
