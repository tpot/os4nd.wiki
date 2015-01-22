# Create credentials and guest account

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

# Create networking for guest user

We're still only testing locally, but to test inter-VM connectivity we need to create a network and a subnet that's private to our demonstration tenant:

    $ neutron net-create demo-net
    $ neutron subnet-create demo-net 10.0.0.0/24 --name demo-subnet \
        --allocation-pool start=10.0.0.2,end=10.0.0.254

Take a note of the UUID value that is produced by the `net-create` command above as we will need it when creating virtual machines.  Use the `neutron net-list` command to show it again.

To enable ssh logins without a password, create a ssh key pair and add it to the server:

    $ ssh-keygen -f ~/.ssh/id_rsa_demo
    $ nova keypair-add --pub-key ~/.ssh/id_rsa_demo.pub demo-key

# Test VM creation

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
    
    $ nova boot test1 --flavor 1 --image cirros --key-name demo-key --nic net-id=DEMO_SUBNET_ID
    $ nova boot test2 --flavor 1 --image cirros --key-name demo-key --nic net-id=DEMO_SUBNET_ID

Since we have no external network we will need to log in via VNC.  Use a web browser to access the console via the URL produced by the `get-vnc-console` commands below: 

    $ nova get-vnc-console test1 novnc
    $ nova get-vnc-console test2 novnc

The username and password for the Cirros image are shown on the console when the boot process completes, but for reference they are `cirros` and `cubswin:)` respectively.

Each virtual machine should be able to ping the other from the console.  You will need to find out the IP addresses of the virtual machines using the `nova show` command.  (Some properties have been removed from the following text for brevity).

    $ nova show test1
    +--------------------------------------+----------------------------------------------------------+
    | Property                             | Value                                                    |
    +--------------------------------------+----------------------------------------------------------+
    | created                              | 2015-01-01T23:43:11Z                                     |
    | demo-net network                     | 10.0.0.11                                                |
    | flavor                               | m1.tiny (1)                                              |
    | id                                   | 59d8cf15-a0de-4bd9-baf0-a9df474e4f65                     |
    | image                                | cirros (95bf5dcb-e599-4cfc-a1ab-254b48e1a987)            |
    | key_name                             | z400                                                     |
    | name                                 | test1                                                    |
    | security_groups                      | default                                                  |
    | status                               | ACTIVE                                                   |
    | tenant_id                            | 4ca67d8f22a5409a929b8115de2eb070                         |
    | updated                              | 2015-01-01T23:43:16Z                                     |
    | user_id                              | bf6760ff5dd54bd490de1de5540eadad                         |
    +--------------------------------------+----------------------------------------------------------+

    $ nova show test2
    +--------------------------------------+----------------------------------------------------------+
    | Property                             | Value                                                    |
    +--------------------------------------+----------------------------------------------------------+
    | created                              | 2015-01-01T23:43:18Z                                     |
    | demo-net network                     | 10.0.0.12                                                |
    | flavor                               | m1.tiny (1)                                              |
    | id                                   | 6feb279d-a38d-4fb3-b20d-3038ffbb47ba                     |
    | image                                | cirros (95bf5dcb-e599-4cfc-a1ab-254b48e1a987)            |
    | key_name                             | z400                                                     |
    | name                                 | test2                                                    |
    | security_groups                      | default                                                  |
    | status                               | ACTIVE                                                   |
    | tenant_id                            | 4ca67d8f22a5409a929b8115de2eb070                         |
    | updated                              | 2015-01-01T23:43:24Z                                     |
    | user_id                              | bf6760ff5dd54bd490de1de5540eadad                         |
    +--------------------------------------+----------------------------------------------------------+

Log in using the VNC console and test network connectivity:

![Ping test between virtual machines](https://raw.githubusercontent.com/tpot/os4nd/master/images/ping-test.png)

***

Next step: [Configure and test external networking](https://github.com/tpot/os4nd/wiki/Configure-and-test-external-networking)<br>
Previous step: [Installing OpenStack using Chef](https://github.com/tpot/os4nd/wiki/Installing-OpenStack-Icehouse-using-Chef)