Create public network, which is a slice out of your existing network.  For example a home network might typically be home at a CIDR of 192.168.1.0/24 with a gateway and DNS server of 192.168.1.1.

Tweak your DNS server to only hand out IP addresses on the range ending at 192.168.1.127, leaving half of the available network 192.168.1.127 - 192.168.1.254 for floating IPs.

    $ neutron net-create public-net --router:external=True --shared
    $ neutron subnet-create public-net 192.168.1.0/24 \
        --allocation-pool start=192.168.1.128,end=192.168.1.254 \
        --disable-dhcp --name public-subnet

Creating a local per-tenant network

    $ neutron net-create demo-net
    $ neutron subnet-create demo-net 10.0.0.1/24 --name demo-subnet --dns-nameservers list=true 10.0.0.1

    $ nova boot --flavor 1 --image cirros demo1 --nic net-id=7d31b8ac-4cbd-46f7-831d-ec1bd4fe66db
