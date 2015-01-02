There are two parts to getting external networking going - creating an external network, and then creating a router to forward packets between the tenant network and the external network.  

## Creating an external network

The external network is a record inside OpenStack of an existing physical network.  If you are installing an OpenStack server at home, your home router might be configured to be a class C network, perhaps in the 192.168.0.0 - 192.168.255.255 range.  Here's the configuration of my router at home:

<table>
<tr><td>Network</td><td>192.168.1.0/24 (254 IP addresses)</td></tr>
<tr><td>Gateway</td><td>192.168.1.1</td></tr>
<tr><td>Nameserver</td><td>192.168.1.1</td></tr>
<tr><td>DHCP</td><td>Enabled, 192.168.1.2 - 192.168.254</td></tr>
</table>

We will be using this configuration as an example for this section.  Note that the commands executed here should be done as the administrator user, not the demo user unless mentioned otherwise.

Create a Layer 2 network that represents our external home network.  The `--shared` option means that any tenant can create a port on this network.  The `--router:external=True` means that this network is part of a physical network, and thus exists outside of OpenStack.

    $ source env-admin.sh
    $ neutron net-create public-net --shared --router:external=True

Create a Layer 3 network that represents a slice of our external home network.  

    $ neutron subnet-create public-net 192.168.1.0/24 --name public-subnet \
        --gateway 192.168.1.1 --enable_dhcp=False

Note that we must turn off DHCP for this network as there is already a DHCP server running.

## Creating a router

Now that we have created an external network, we need to link it to the tenant network created by the demo user.  These commands should be executed as the demo user:

    $ source env-demo.sh
    $ neutron router-create demo-router
    Created a new router:
    +-----------------------+--------------------------------------+
    | Field                 | Value                                |
    +-----------------------+--------------------------------------+
    | admin_state_up        | True                                 |
    | external_gateway_info |                                      |
    | id                    | 023fc0a6-9f8c-4354-8ea2-2a8a63038eff |
    | name                  | demo-router                          |
    | status                | ACTIVE                               |
    | tenant_id             | 4ca67d8f22a5409a929b8115de2eb070     |
    +-----------------------+--------------------------------------+

Link up one side of the router to the external network.  The arguments to the `neutron router-gateway-set` subcommand are the ID of the router which you can obtain from the `neutron router-create` command above, or by running `neutron router-list`, followed by the ID of the network that the router connects to.  This is the public network created above.

    $ neutron net-list
    +--------------------------------------+------------+-----------------------------------------------------+
    | id                                   | name       | subnets                                             |
    +--------------------------------------+------------+-----------------------------------------------------+
    | 2b4f74cd-5342-45f1-a10e-a23293f8e0b0 | public-net | 50f762d5-f42a-44c3-9cb6-72674b81aff6 192.168.1.0/24 |
    | 7d31b8ac-4cbd-46f7-831d-ec1bd4fe66db | demo-net   | acd01bcb-f435-4ef5-a5e1-6b7bdb518a16 10.0.0.0/24    |
    +--------------------------------------+------------+-----------------------------------------------------+

    $ neutron router-gateway-set 023fc0a6-9f8c-4354-8ea2-2a8a63038eff 2b4f74cd-5342-45f1-a10e-a23293f8e0b0
    Set gateway for router 023fc0a6-9f8c-4354-8ea2-2a8a63038eff

Link the other side of the router to the demo tenant's subnet `demo-subnet` (not the tenant's network `demo-net`).  The format for this command is `neutron router-interface-add` followed by the router ID, then the subnet ID.

    $ neutron subnet-list
    +--------------------------------------+-------------+----------------+----------------------------------------------------+
    | id                                   | name        | cidr           | allocation_pools                                   |
    +--------------------------------------+-------------+----------------+----------------------------------------------------+
    | 50f762d5-f42a-44c3-9cb6-72674b81aff6 | public      | 192.168.1.0/24 | {"start": "192.168.1.128", "end": "192.168.1.254"} |
    | acd01bcb-f435-4ef5-a5e1-6b7bdb518a16 | demo-subnet | 10.0.0.0/24    | {"start": "10.0.0.2", "end": "10.0.0.254"}         |
    +--------------------------------------+-------------+----------------+----------------------------------------------------+

    $ neutron router-interface-add 023fc0a6-9f8c-4354-8ea2-2a8a63038eff acd01bcb-f435-4ef5-a5e1-6b7bdb518a16

## Testing external connectivity for the VMs

By creating an external network, a router and connecting them to the demo tenant's network, we should have a path to the Internet and back for our virtual machines.  Log in to one of the VMs and test external connectivity.

![External ping test](https://raw.githubusercontent.com/tpot/os4nd/master/images/external-ping-test.png)

***

Previous step: [Configure demo user and test VMs](https://github.com/tpot/os4nd/wiki/Configure-demo-user-and-test-local-virtual-machines)<br>
Next step: [Configure and test floating IP addresses](https://github.com/tpot/os4nd/wiki/Configure-and-test-floating-IP-addresses)