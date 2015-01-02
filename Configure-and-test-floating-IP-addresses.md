Having access to the Internet for our virtual machines makes them much more useful, but allowing incoming connections is even more handy.  In OpenStack we can achieve this by creating a pool of IP addresses on the external network and mapping them to virtual machines.

This step requires some modification to the DHCP server of your home router, or coordination with your network administrator if you are trying this on an office network.  The modification is to set aside a set of IP addresses that the DHCP server does not manage.  For my home network, the DHCP server was configured to allocate addresses from the range `192.168.1.2` to `192.168.1.254`.  I split this range into two, and modify the configuration of the DHCP server to respond to the range `192.168.1.2` to `192.168.1.127`.  This leaves the top half of the network, `192.168.1.128` to `192.168.1.254` available for the OpenStack server to use.

When we created the subnet on our external network in the previous section we didn't specify an allocation pool.  Unfortunately in the Icehouse release of OpenStack, we can't modify the allocation pools after a subnet has been created.  This feature is available in the next release, Juno but hasn't been back ported to Icehouse.

Let's delete and recreate `public-subnet` but with an allocation pool.

    $ source env-admin.sh
    $ neutron subnet-delete public-subnet
    $ neutron subnet-create --name public-subnet --allocation-pool start=192.168.1.128,end=192.168.1.254 public-net 192.168.1.0/24 --disable-dhcp



***

Previous step: [Configure and test external networking](https://github.com/tpot/os4nd/wiki/Configure-and-test-external-networking)<br>
Next step: []()