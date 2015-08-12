# Overview
We are proposing a new set of use cases for OpenStack and a set of 
changes to enable a multi-landlord cloud model, where multiple service
providers can cooperate (and compete) to stand up services in a single
cloud. This wiki page first describes the model and then our plan for a 
end-to-end demo by the Tokyo summit. 

#Motivation and High-level use cases

All current clouds are stood up by a single company or organization,
creating a vertically integrated monopoly.  Any competition is between
entire clouds and is limited by the customer's ability to move their
data over the connectivity between clouds.  We think an alternative
model is possible, where different organizations can stand up
individual services in the same data centers, and the customer (or
intermediaries acting on their behalf) can pick and choose between
them.  We call this model of having multiple landlords in a cloud an
Open Cloud eXchange ([OCX](http://www.cs.bu.edu/fac/best/res/papers/ic14.pdf)).

The OCX model would enable more innovation by technology companies,
enable cloud research and provide more choice to cloud consumers. We
are developing this model in a new public cloud, the Massachusetts
Open Cloud (MOC), that is just being started in the
[MGHPCC](http://www.mghpcc.org) data center shared between Boston
University, Harvard University, the Massachusetts Institute of
Technology, Northeastern University, and the University of
Massachusetts.  Some use cases being explored in the context of the
MOC illustrate the potential of this model:

- Harvard and MIT both stand up their own OpenStack cloud for
  students, but provide resources on-demand to the MOC that can be used
  by researchers that collaborate between the universities and by
  external users.  
- A storage company stands up a new innovative block storage service
  on a few racks in the MGHPCC, operates it themselves, and makes it
  available to users of the MOC and/or the individual university
  clouds.  The storage company is in total control of price,
  automation, and SLA for the service, and users can choose if they
  want to use the service.
- A company stands up a new compute service with innovative hardware
  (e.g., FPGAs, crypto accellerator) or pricing model.  A customer
  with a two Petabyte disk volume can switch to using that compute
  without having to move the data.
- A research group at Boston University and Northeastern develops a
  highly elastic compute service that can checkpoint 1000s of servers
  in seconds into SSD, and broadcast provision a distributed
  application to allow an interactive medical imaging application that
  wants 1000s of servers for a few seconds. 
- A security sensitive life sciences company exploits software from
  the [MACS](http://www.bu.edu/hic/research/macs/) project to
  distribute their data across two storage services from non-colluding
  providers.  The data is accessed from a Nova compute service running
  on a trusted compute platform developed collaboratively with
  Intel. Since all services are deployed in the same datacenter, the
  computation is efficient.
- Students in a [cloud computing course](https://okrieg.github.io/EC500/index.html)  offered by Northeastern and 
  Boston University faculty
  develop and stand up an
  experimental proxy service for open stack services that provides
  users of the MOC a Swift service that combines the inventory of
  multiple underlying Swift services.

We believe solutions to the problems of the OCX model will improve
OpenStack generally from a security and reliability
perspective. Solving the problems of multiple providers/landlords that
don't trust each other also brings defense in depth for a single
provider cloud; potentially preventing an exploit of one service from
compromising an entire cloud.

We will be doing this work in the context of the newly annouced
[Mercador](https://wiki.openstack.org/wiki/Mercador) project.  The
Mercador focus was originally on federation of resourcs between
untrusting single provider clouds.  When the two teams met, we
realized that the two projects solve orthogonal but complementary
problems, and we decided by joining forces we can help ensure that the
(still orthogonal) development efforts don't come up with solutions
that are incompatible.

# Demo Plan
We plan to have an end-to-end demo by the Tokyo summit. We first outline use cases, 
then design assumptions, then details on each use case

## Low-level use cases
- boot image from Openstack B into Openstack A, fleshed out, assuming command line:
- mount volume from BU Openstack to MOC Openstack instance
- mount BU Openstack volume to NU Openstack VM in MOC Openstack project
- in a project deploy one VM on NU, one on BU, have sit on same network

## Design assumptions and notes
- We will refer to an OpenStack instance as a Keystone, since thats the one required service (you might have only storage, or only compute in an OpenStack instance, but you will always have a keystone).
- In current version, assume user always queries all keystones, i.e. we don't keep track of a subset of keystones that he actually using; in the long term we wil want to keep track for each project what keystones.
- Each project has a **home** Keystone
- All other keystones for the project are **foreign** Keystone
- To make below efficient, we will need to cache clients for
  - for each service, you maintain the service client object, reference to keystone client object that controls it.  If it fails, we return back error, and mark it as a object that needs to be re-initialized.  When user gets error, types in passord... library will go through all timed out objects and re-initialize based on new SAML assertion. Probably organize as a hash of keystone clients based on keystone end-point, then keep list per keystone of the service end-points.  
  - in first version, we won't do this caching

## Remote mounting use case details
- Init **home** client for keystone connection using username and password
- Init **foreign** client with SAML from home keystone
- get list all keystone endpoints which have a nova endpoint (iterating through all keystone catalogs)
- create a nova client for each of above
- make call to each nova client to get quota
- user selects Nova end-point to use, keeping track of keystone client (or token) and nova end point for subequent calls
- list all images (same as above, go through keystone catalog's looking for glance, init glance client, list images...)
- user picks image, based on UUID and keystone end point B; note, we need the keystone to pass to nova A, see below
- Using nova client A, call create vm, passing image UUID and keystone endpoint B as auth_url for image
- nova creates 




## Implications
- 

## Deadlines

- Keystone Midcycle is July 15
- Openstack Summit is Oct 27 - Oct 30
- Submission deadline for the summit is July 15

## Planning and getting involved
Planning for this project will happen on this trello board: (https://trello.com/b/BQQFdyLx/os-mix-match-federation).

To get involved, please send email to (mail:moc-team-list@bu.edu) and/or join the #moc irc channel on freenode. 


## Miscellaneous notes
- Glance use case
  - Code flow:
    - API call enters nova-api: "Boot from volume at Glance B"
    - nova-api talks to nova-compute over message bus
    - nova-compute talks to Glance API to get information about image
      - Nova sees that it has to talk to Glance B
      - Nova asks its own Keystone for a catalog
      - Nova looks up remote cluster B in the catalog
      - Nova auths to Keystone of cluster B [using SAML, K2K, etc]
      - Nova gets a service catalog for cluster B
      - Nova looks up Glance in cluster B service catalog  [yes, this is a change]
      - Nova makes api call to Glance in cluster B
      - Receives information about that image
    - nova-compute does backend-specific things (like editing libvirt XML)
      - This doesn't use Openstack APIs or authentication
      - For Ceph, it uses Ceph auth, etc...
      - glance agent talks to storage backend using Ceph protocol, Swift, etc...
  - Changes needed to accomplish the above changes
    - Modify API call to list a Glance endpoint
    - Modify database to be able to store that
    - Modify messagebus protocol to contain that information
    - Make nova-compute locate correct Keystone auth_api endpoint from service_catalog
    - Make nova-compute get Glance API endpoint out of service catalog rather than config file
    - Make glance-client auth to remote cloud using SAML, K2K [change to keystone-auth]
  - Possible wrinkles:
    - Getting all of the right Glance agents installed on compute nodes
      - Some investigation work in multiple backends needed
      - Different combinations of Glance backend and Nova ephemeral storage backend cause different behaviors
        - Glance in ceph, Nova on the node [download it]
        - Glance in ceph, Nova in ceph [clone image]
        - Glance in ceph, Nova in different ceph?
          - Can Nova maybe use multiple backends for its ephemeral storage?
        - Others
    - Does ephemeral storage ever go in Cinder?
    - Is there communication between Glance agent and Glance server over the messagebus?
      - Answer:  Doesn't look like it
- Notes from Keystone midcycle 7/17
  - use ephemeral user in mapping rules
  - Multiple Cinder backends active in nova at once
  - Database changes (add 'service provider' and 'service id' columns)
    - Does Cinder know anything about instances and/or images?
    - Does Glance know anything about volumes and/or instances?
  - Figure out what's going on with the 'session' objects in Nova
  - Choose a provisional API change (can change later)
  - Write code to get list of Service Providers from Keystone catalog
  - Write code to select correct SP based on API call
  - Call graph for demo (better show how the debugging) (set agent header)




###Important locations in the code:

    /opt/stack/nova/api/openstack/compute/contrib/volumes.py, 308
        Entry point for attach-volume API call in nova-api
    /opt/stack/nova/nova/compute/api.py, 3015-ish
        This is where all of the real control flow is, in nova-api.
        We need to get the extra information to here, and then get
        it to all of the functions that are called here, including
        across the message bus.  Nothing happens after it either.
    /opt/stack/nova/nova/compute/manager.py
        Entry point for API calls in nova-compute
    /opt/stack/nova/nova/virt/libvirt/volume.py
        Location of Cinder backend "agents" when running on libvirt

###Comparisons to mercador
* Mercador doesn't want to expose any information for the user - we need to expose project for quota polling
* Mercador want's to just add a virtual region which points to the remote cluster... not enable mix and match. They are trying to avoid *all* cross region addressing through API.


## Current unexplained bugs

- Volume detach sometimes mysteriously doesn't work (even where volume attach just worked)

## Tokyo POC : Library/API
Change the `create_server_volume` function in `/usr/local/lib/python2.7/dist-packages/novaclient/v2/volumes.py`::

    def create_server_volume(self, server_id, volume_id, device, service_provider=None)
        """
        Attach a volume identified by the volume ID to the given server ID
        :param server_id: The ID of the server
        :param volume_id: The ID of the volume to attach.
        :param device: The device name
        :rtype: :class:`Volume`
        """
    
        if service_provider is None:
            body = {'volumeAttachment': {'volumeId': volume_id,
                                         'device': device}}
        else:        
            body = {'volumeAttachment': {'volumeId': volume_id,
                                         'device': device,
                                         'serviceProvider': service_provider}}
        return self._create("/servers/%s/os-volume_attachments" % server_id,
                            body, "volumeAttachment")

Change the `do_volume_attach` function in `/usr/local/lib/python2.7/dist-packages/novaclient/v2/shell.py`::

    @cliutils.arg(
        'server',
        metavar='<server>',
        help=_('Name or ID of server.'))
    @cliutils.arg(
        'volume',
        metavar='<volume>',
        help=_('ID of the volume to attach.'))
    @cliutils.arg(
        'device', metavar='<device>', default=None, nargs='?',
        help=_('Name of the device e.g. /dev/vdb. '
           'Use "auto" for autoassign (if supported)'))
    @cliutils.arg(
        '--service-provider', metavar='<service_provider>', default=None, nargs='?',
        help=_('Name of the service provider e.g. NEU '))
    def do_volume_attach(cs, args):
        """Attach a volume to a server."""
        if args.device == 'auto':
            args.device = None
        volume = cs.volumes.create_server_volume(_find_server(cs, args.server).id,
                                             args.volume,
                                             args.device,
                                             args.service_provider)
        _print_volume(volume)


## How nova makes database changes
- Nova uses a Python library called SQL-Alchemy for database abstraction and access. It can be found under nova/nova/db/sqlalchemy/
- The database name is nova. 
- The nova-conductor service is the only service that writes to the database. 
- The other Compute services access the database through the nova-conductor service. If nova-conductor is not   used, entries to the database are mostly written by the nova-scheduler service, although all services must be able to update entries in the database.
- Architecture of Nova throttles all database querying through the Nova Conductor service
- Important python files to look at for database related changes:
- nova/nova/conductor/api.py , it Handles all requests to the conductor service.
- nova/nova/db/api.py , All functions in this module return objects that implement a dictionary-like interface. Currently, many of these objects are sqlalchemy objects that implement a dictionary interface.
- nova/nova/conductor/manage.py handles database request from other nova services
- nova/nova/objects/instances , it represents attributes of an instance 
- nova/nova/objects/instances_mapping.py
- nova/nova/objects/cell_mapping
- nova/nova/objects/block_device.py