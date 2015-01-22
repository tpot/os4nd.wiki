# Install Chef and download cookbooks

We are now ready to actually install OpenStack.  We will be using [Chef](http://getchef.com) and the [Stackforge cookbooks](https://github.com/stackforge/openstack-chef-repo).  Chef and the Stackforge cookbooks provide a method of installing and configuring OpenStack with some sensible defaults - a task which is quite complicated if done by hand.  By providing some basic details about your desired OpenStack environment, Chef will prom

First start by installing the Chef development kit.  Go to https://downloads.getchef.com/chef-dk and download then install the chefdk package, or directly download and install the package using the following commands:

    $ sudo apt-get install wget -y
    $ wget http://opscode-omnibus-packages.s3.amazonaws.com/ubuntu/12.04/x86_64/chefdk_0.3.2-1_amd64.deb
    $ sudo dpkg -i chefdk_0.3.2-1_amd64.deb

Secondly check out the stable/icehouse branch of the top-level Stackforge cookbook:

    $ sudo apt-get install git -y
    $ git clone -b stable/icehouse https://github.com/stackforge/openstack-chef-repo
    $ cd openstack-chef-repo

Download all the dependent cookbooks referenced by the top-level Stackforge cookbook.  This will create a cookbooks subdirectory with a self-contained set of cookbooks for installing OpenStack Icehouse:

    $ berks vendor cookbooks

# Create configuration file for Chef

Let's download an environment-specific configuration file for our single-node installation and store it locally:

    $ cat > environments/allinone-physical-host.json << __EOF__
    {
      "name": "allinone-physical-host",
      "override_attributes": {
        "openstack": {
          "developer_mode": true,
          "compute": {
            "network": {
              "service_type": "neutron"
            }
          },
          "network": {
            "service_plugins": ["neutron.services.l3_router.l3_router_plugin.L3RouterPlugin"]
          },
          "endpoints": {
            "host": "192.168.1.2",
            "bind-host": "0.0.0.0"
          }
        }
      }
    }
    __EOF__

The IP address in the endpoints dictionary at the end of the file needs to be replaced with the IP address of your server, or use `127.0.0.1` if you only plan to access your server locally.  Note that the OpenStack web interface will not be available if localhost is specified as the endpoint host.  This configuration file is also available as a [Gist](https://gist.github.com/tpot/62a4a1fe80c9efdadc05).

If you are installing OpenStack onto a virtual machine instead of a physical host, a slight tweak to not use KVM is required.  See this [Gist](https://gist.github.com/tpot/91f0ecb1ddfad109fd05) for details.  This configuration is effectively running qemu inside KVM which can be a bit slow, and is really only suitable for demonstration purposes.

# Run Chef to install OpenStack

Finally run the Chef client program to install OpenStack on the node.  We're specifying the Chef environment downloaded in the previous paragraph to install in a virtual machine host and have an all-in-one installation, that is every service required for OpenStack compute-as-a-service on a single server.  This command may take 10-15 minutes to complete depending on disk and network speed.

    $ sudo chef-client -z -E allinone-physical-host -o 'role[allinone-compute]'

If the Chef command does not complete successfully there are several options for moving forward.  Sometimes there is some transient error or confusion within Chef so simply re-running the `chef-client` command will be enough for it to work.  Chef produces copious information about what it is doing and exactly what went wrong so applying some standard system administration troubleshooting techniques can be performed, despite you not knowing any details about how Chef works.  Finally, doing a fresh re-image of the OS and repeating the install process will work.

***

Previous step: [Provisioning a base server](https://github.com/tpot/os4nd/wiki/Provisioning-a-base-server)<br>
Next step: [Local testing](https://github.com/tpot/os4nd/wiki/Configure-demo-user-and-test-local-virtual-machines)