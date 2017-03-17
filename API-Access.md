<!-- linky links -->
[CLI Cheat Sheet]: http://docs.openstack.org/user-guide/cli-cheat-sheet.html
[Openstack End User Guide]: http://docs.openstack.org/user-guide/
[1]: http://docs.openstack.org/user-guide/common/cli-install-openstack-command-line-clients.html

## Background

Most of this tutorial has been focused on interacting with OpenStack via the Horizon GUI.  But anything you can do in Horizon can also be done by interacting directly with the Openstack API, either using a command-line client or writing scripts that make use of the OpenStack python clients.

The steps in this section can be performed from any machine with Internet access. You will need to install packages on the machine, which depending on your setup might require either admin access, or installing them in a local environment. 

This section assumes you have some familiarity with Python.  If not, there are a number of excellent tutorials around the web. The official Python.org [Getting Started](https://www.python.org/about/gettingstarted/) page is a good starting point.

## Setting up API Access
Navigate: Project -> Compute -> Access & Security.  Choose the "API Access" tab under the Access & Security header.

[[tutorial_screenshots/liberty/api_access.png| API Access]]

You will see a list of URL endpoints for each OpenStack service.  Don't worry about those for now, these are typically provided to your client script during the process of Keystone authentication.

Click "Download OpenStack RC File".  If you are going to be interacting with the Object Store using an s3 interface, you will also want to click "Download EC2 Credentials".  Save the resulting files to the local disk where you will be running the script.
  
## Install required packages

In this tutorial we will use Python, which allows us to use the native Python bindings for OpenStack APIs.  However there are many libraries available for other language, with varying levels of development activity and support.  You can read more about these here: [Software Development Kits](https://wiki.openstack.org/wiki/SDKs). 

Detailed instructions on installing openstack clients can be found in the End User Guide page on [command line clients][1].

The official instructions recommend using pip to install the clients, but if for some reason you need to avoid pip, you may be able to install the packagages from your OS package manager.  For example the Red Hat/CentOS client package is `python-openstackclient`.

Each OpenStack service has its own client.  However, current and future OpenStack releases are moving toward a single, unified client.  You should start by installing this common client:

    # pip install python-openstackclient

Development of the common client is an ongoing process, and you might well find that you need features which are only available from the individual clients.  In this case, you can install the relevant individual client alongside the common client.  The syntax is:

    # pip install python-$PROJECTclient

where $PROJECT is the service name, such as `cinder`, `nova`, or `neutron`. The full list of clients can be found in the [guide][1], although keep in mind that not all the listed services are offered in the MOC OpenStack installation.

## Command Line setup

To use the clients on the command line, you must set some environmental variables.  The easiest way to do this is to run the OpenStack RC csript you downloaded earlier.  Find the file (by default it will be named `project-openrc.sh` where project is the name of your OpenStack project).  Source the file:

    [kamfonik@ezio ~]$ source tutorial_project-openrc.sh
    Please enter your OpenStack Password:

You will be prompted for the password to your OpenStack account.  Note that it doesn't actually check that you got it right at this step, so if you have trouble authenticating later, run the script again and enter your password again, in case you made a typo.

What this script does is set the following environment variables:

    OS_AUTH_URL       # the URL endpoint to interact with Keystone
    OS_TENANT_ID      # the ID of your OpenStack project
    OS_TENANT_NAME    # the name of your OpenStack project
    OS_PROJECT_NAME   # the name of your OpenStack project
    OS_USERNAME       # your username
    OS_PASSWORD       # your password
    OS_REGION_NAME    # OpenStack region name, which in our case is 'MOC_Kaizen'

Note that "project" and "tenant" both refer to the same thing, your OpenStack project.

## OpenStack Hello World

To test that you have everything configured, try out some commands.  The following command lilsts all the images available to your project:

    [kamfonik@ezio ~]$ openstack image list
    +--------------------------------------+------------------------------------------+--------+
    | ID                                   | Name                                     | Status |
    +--------------------------------------+------------------------------------------+--------+
    | 64599610-2952-4a1f-9291-2711c966905c | Sahara: Vanilla-MOCRemix on Ubuntu 14.04 | active |
    | df9982fb-aac7-48d4-ad78-93c3105a5d68 | Sahara: Storm 0.9.2 on Ubuntu 14.04      | active |
    | 0fd4d588-77de-4567-afc4-7433ad94fb98 | Sahara: Vanilla 2.7.1 on Ubuntu 14.04    | active |
    | d47e31d3-50e4-4c73-a65c-db17c423e044 | Sahara: Vanilla 2.7.1 on CentOS 6.6      | active |
    | 599fdf40-1fd9-4cda-9d9b-8d91e76d6195 | Sahara: Spark 1.3.1 on Ubuntu 14.04      | active |
    | 0f613a03-a85b-4ce5-be65-2431d9715040 | centos_bmi                               | active |
    | 454d6106-bb8d-4cc4-a8e7-1c0c6ed126ef | centos-6.7                               | active |
    | 3dae6817-36bb-4476-b68f-e743ae5490f3 | ubuntu16.04                              | active |
    | bd62fbfb-937b-4e2c-b4c1-99c7a80841f4 | hortonworks-sandbox                      | active |
    | 07944e19-2474-47e6-8412-57f2c1826570 | cirros-0.3.4-x86_64-disk.img_alt         | active |
    | 30bbd7e6-3a33-4cc3-8cb7-35b797617ac9 | cirros-0.3.4-x86_64-disk.img             | active |
    | 3dfb6cd0-9bf8-4106-b6ef-e735542fb669 | ubuntu-14.04                             | active |
    | 895a5bd0-9508-4c39-ab1c-b19337e61068 | ubuntu-15.10                             | active |
    | 79e50158-1526-4602-b859-6465986e942c | RHEL7.1                                  | active |
    | afba46bb-8be3-4d0f-a845-a3f8ba1cd596 | Centos 7 -RAW                            | active |
    | ef8d3b1d-8639-4e3b-9129-a9aad2c717a1 | Centos 7                                 | active |
    +--------------------------------------+------------------------------------------+--------+


If you have launched some instances already, the following command shows a list of your project's instances:

    [kamfonik@ezio Downloads]$ openstack server list
    +--------------------------------------+------------------+---------+---------------------------------------+
    | ID                                   | Name             | Status  | Networks                              |
    +--------------------------------------+------------------+---------+---------------------------------------+
    | 0ec026ff-1014-4953-9660-0b6386915562 | test             | ACTIVE  | kamfonik-net=10.20.8.15               |
    | 5e1a685b-db75-4af1-8b1a-c077c1e8b9e4 | kamfonik-gw      | ACTIVE  | kamfonik-net=10.20.8.9,               |
    | 34898710-8cf9-44db-9212-32539876e17c | kamfonik-gateway | SHUTOFF | kamfonik-net=10.20.8.8                |
    | c04b34d9-b684-40a3-9873-b1bd7daf08bf | inventory-dev    | ACTIVE  | kamfonik-net=10.20.8.5                |
    +--------------------------------------+------------------+---------+---------------------------------------+
  
If you don't have any instances, you will get the error `list index out of range`, which is why we didn't suggest this command for your first test:

    [kamfonik@ezio ~]$ openstack server list
    list index out of range

If you see this error:
   
    [kamfonik@ezio moc-public.wiki]$ openstack server list
    The request you have made requires authentication. (HTTP 401) (Request-ID: req-6a827bf3-d5e8-47f2-984c-b6edeeb2f7fb)

Then your environment variables are likely not configured correctly.  The most common reason is that you made a typo when entering your password.  Try sourcing the rc script again and retyping it.

You can type `openstack -h` to see a list of available commands.  There is also a useful [CLI cheat sheet] maintained in the End User guide. 

Note that this includes some admin-only commands. If you try one of these by mistake, you might see this output:

    [kamfonik@ezio ~]$ openstack user list
    You are not authorized to perform the requested action: admin_required (HTTP 403) (Request-ID: req-60ceb1b8-a90f-407a-84dd-66e0d4b40869)

Depending on your needs, this might be sufficient.  If you just occasionally want to run 1 or 2 of these commands from your terminal, you can do it manually or write a quick bash script that makes use of this CLI.  However, this isn't a very optimized  way to do complex interactions with OpenStack.  For that, you want to write scripts that interact with the python bindings directly.

Pro Tip: If you find yourself fiddling extensively with awk and grep to extract things like project IDs from the CLI output, it's time to move on to using the SDK or the python clients directly in your scripts.

***

#### Next: [[Python SDK]]
##### Previous: [[Object Storage]]
[[Openstack Tutorial Index]]
