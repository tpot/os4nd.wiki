We now have a basic but functional OpenStack installation.  We can test things out by creating a few test virtual machines and verifying that they basically work.

First let's set some credentials to access OpenStack as an Administrator and get started.

    $ cat > env-admin.sh << __EOF__
    export OS_AUTH_URL=http://localhost:35357/v2.0
    export OS_TENANT_NAME=admin
    export OS_USERNAME=admin
    export OS_PASSWORD=admin
    __EOF__

Add these credentials to the environment every time you need to use them:

    $ source env-admin.sh

Now we need a non-administrator user to test out our installation:

    $ keystone tenant-create --name demo
    $ keystone user-create --name demo --tenant demo --pass demo

Create a credentials file to store these credentials also

    $ cat > env-demo.sh << __EOF__
    export OS_AUTH_URL=http://localhost:35357/v2.0
    export OS_TENANT_NAME=demo
    export OS_USERNAME=demo
    export OS_PASSWORD=demo
    __EOF__

Source these credentials so we are acting as the demo user and not admin:

    $ source env-demo.sh

We're still only testing locally, but to test inter-VM connectivity we need to create a network and a subnet that's private to our demonstration tenant:

    $ neutron net-create demo-net
    $ neutron subnet-create demo-net 10.0.0.0/24 --name demo-subnet --allocation-pool start=10.0.0.2,end=10.0.0.254

To enable ssh logins without a password, create a ssh key pair and add it to the server:

    $ ssh-keygen -f ~/.ssh/id_rsa_demo
    $ nova keypair-add --pub-key ~/.ssh/id_rsa_demo.pub demo-key

Now we're ready to create our first virtual machines.  OpenStack comes pre-loaded with a minimal version of Linux  that we will use for the moment.  Create a virtual machine using cirros:

    $ nova image-list
    +--------------------------------------+--------+--------+--------+
    | ID                                   | Name   | Status | Server |
    +--------------------------------------+--------+--------+--------+
    | 41847455-226e-4765-a170-0d85dce329ef | cirros | ACTIVE |        |
    +--------------------------------------+--------+--------+--------+
    
    $ nova flavor-list
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
    | ID | Name      | Memory_MB | Disk | Ephemeral | Swap | VCPUs | RXTX_Factor | Is_Public |
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
    | 1  | m1.tiny   | 512       | 1    | 0         |      | 1     | 1.0         | True      |
    | 2  | m1.small  | 2048      | 20   | 0         |      | 1     | 1.0         | True      |
    | 3  | m1.medium | 4096      | 40   | 0         |      | 2     | 1.0         | True      |
    | 4  | m1.large  | 8192      | 80   | 0         |      | 4     | 1.0         | True      |
    | 5  | m1.xlarge | 16384     | 160  | 0         |      | 8     | 1.0         | True      |
    +----+-----------+-----------+------+-----------+------+-------+-------------+-----------+
    
    $ nova boot test1 --flavor 1 --image cirros --key-name demo-key
    $ nova boot test2 --flavor 1 --image cirros --key-name demo-key

Since we have no external network we will need to log in via VNC.

    $ nova get-vnc-console test1 novnc
    $ nova get-vnc-console test2 novnc

The username and password for the Cirros image are shown on the console when the boot process completes, but for reference they are `cirros` and `cubswin:)` respectively.

***

Next step: []()
Previous step: [Installing OpenStack using Chef](https://github.com/tpot/os4nd/wiki/Installing-OpenStack-Icehouse-using-Chef)