# Create floating IP address pool

Having access to the Internet for our virtual machines makes them much more useful, but allowing incoming connections is even more handy.  In OpenStack we can achieve this by creating a pool of IP addresses on the external network and mapping them to virtual machines.

This step requires some modification to the DHCP server of your home router, or coordination with your network administrator if you are trying this on an office network.  The modification is to set aside a set of IP addresses that the DHCP server does not manage.  For my home network, the DHCP server was configured to allocate addresses from the range `192.168.1.2` to `192.168.1.254`.  I split this range into two, and modify the configuration of the DHCP server to respond to the range `192.168.1.2` to `192.168.1.127`.  This leaves the top half of the network, `192.168.1.128` to `192.168.1.254` available for the OpenStack server to use.

When we created the subnet on our external network in the previous section we didn't specify an allocation pool.  Unfortunately in the Icehouse release of OpenStack, we can't modify the allocation pools after a subnet has been created.  This feature is available in the next release, Juno but hasn't been back ported to Icehouse.

Let's delete and recreate `public-subnet` but with an allocation pool.

    $ source env-admin.sh
    $ neutron subnet-delete public-subnet
    $ neutron subnet-create --name public-subnet \
        --allocation-pool start=192.168.1.128,end=192.168.1.254 \
        public-net 192.168.1.0/24 --disable-dhcp

# Assign floating IP address to a VM

To assign a floating IP to a VM we first need to allocate one from the pool:

    $ neutron floatingip-create public
    Created a new floatingip:
    +---------------------+--------------------------------------+
    | Field               | Value                                |
    +---------------------+--------------------------------------+
    | fixed_ip_address    |                                      |
    | floating_ip_address | 192.168.1.128                        |
    | floating_network_id | 2b4f74cd-5342-45f1-a10e-a23293f8e0b0 |
    | id                  | 6b5563d8-e8b9-4ad5-be1c-50d6eb164ebe |
    | port_id             |                                      |
    | router_id           |                                      |
    | status              | DOWN                                 |
    | tenant_id           | 4ca67d8f22a5409a929b8115de2eb070     |
    +---------------------+--------------------------------------+

Next we assign the address to the port of a virtual machine:

    $ neutron port-list
    +--------------------------------------+------+-------------------+----------------------------------------------------------------------------------+
    | id                                   | name | mac_address       | fixed_ips                                                                        |
    +--------------------------------------+------+-------------------+----------------------------------------------------------------------------------+
    | 6831a861-f097-44da-926e-2b927abfea55 |      | fa:16:3e:1f:c0:ca | {"subnet_id": "acd01bcb-f435-4ef5-a5e1-6b7bdb518a16", "ip_address": "10.0.0.13"} |
    | d414940e-ceb2-4de2-97dc-9cfb4739e6d7 |      | fa:16:3e:2c:35:8b | {"subnet_id": "acd01bcb-f435-4ef5-a5e1-6b7bdb518a16", "ip_address": "10.0.0.1"}  |
    +--------------------------------------+------+-------------------+----------------------------------------------------------------------------------+

Note that the IP address on the port with IP address `10.0.0.13` is the IP address of one of our virtual machines.  Connect the port and the floating IP address together:

    $ neutron floatingip-associate 6b5563d8-e8b9-4ad5-be1c-50d6eb164ebe  6831a861-f097-44da-926e-2b927abfea55

# Test floating IP addresses

Test the floating IP address from the host, or somewhere else on the network:

    $ ping 192.168.1.128

Test logging in via ssh:

    $ ssh cirros@192.168.1.128

***

Previous step: [Configure and test external networking](https://github.com/tpot/os4nd/wiki/Configure-and-test-external-networking)<br>
Next step: []()