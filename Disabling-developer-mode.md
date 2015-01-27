Developer mode is useful for getting started quickly, but it's pretty insecure and for a more serious installation of OpenStack you will need to create randomised credentials for various accounts.

# Generating a data bag secret

Chef uses something called encrypted data bags to manage data values such as passwords or API tokens.  By encrypting credentials we can then check the encrypted files into git and manage this data.

    $ openssl rand -base64 512 | tr -d '\r\n' > openstack_data_bag_secret

This secret needs to be copied to the system that runs Chef.  In the case of our single-node server we just copy the file to /etc/chef.

    $ sudo mkdir -p /etc/chef
    $ sudo cp openstack_data_bag_secret /etc/chef

Let's start creating a random password for the mysql root user and store it in the users data bag:

    $ mkdir -p data_bags/user_passwords
    $ python bin/make-pw-databag-item.py mysqlroot > mysqlroot.json
    $ knife data bag from file -z user_passwords mysqlroot.json --secret-file openstack_data_bag_secret

This command creates a file in the data_bags directory containing the encrypted data:

    $ cat data_bags/user_passwords/mysqlroot.json
    {
      "id": "mysqlroot",
      "mysqlroot": {
        "encrypted_data": "PfE30ph3fsgq+KA4fw0SgwHq8aSMsYW2HE1jW+o38DY=\n",
        "iv": "G8wp4QmbrdK9V+1A6eG9qw==\n",
        "version": 1,
        "cipher": "aes-256-cbc"
      }

Repeat this process to create a bunch of passwords for the database users in the db data bag:

    $ mkdir -p data_bags/db_passwords
    $ for user in nova horizon keystone glance ceilometer neutron cinder heat; do
        python bin/make-pw-databag-item.py $user > $user.json
        knife data bag from file -z db_passwords $user.json --secret-file openstack_data_bag_secret
      done

Create a password for the RabbitMQ user,  by default this is called `guest`:

    $ mkdir -p data_bags/user_passwords
    $ python bin/make-pw-databag-item.py guest > guest.json
    $ knife data bag from file -z user_passwords guest.json --secret-file openstack_data_bag_secret

Create a bootstrap token for use by the system to create users when there aren't any users to begin with:

    $ mkdir -p data_bags/secrets
    $ python bin/make-pw-databag-item.py openstack_identity_bootstrap_token > openstack_identity_bootstrap_token.json
    $ knife data bag from file -z secrets openstack_identity_bootstrap_token.json --secret-file openstack_data_bag_secret

Neutron metadata secret

    $ mkdir -p data_bags/secrets
    $ python bin/make-pw-databag-item.py neutron_metadata_secret > neutron_metadata_secret.json
    $ knife data bag from file -z secrets neutron_metadata_secret.json --secret-file openstack_data_bag_secret

Create password for OpenStack admin user.  Make sure to keep a copy of this password as you will need it to access the web interface or use the OpenStack command line tools.

    $ mkdir -p data_bags/user_passwords
    $ python bin/make-pw-databag-item.py admin > admin.json
    $ knife data bag from file -z user_passwords admin.json --secret-file openstack_data_bag_secret

Create a set of service passwords that are used for each openstack service to access the other, where necessary:

    $ mkdir -p data_bags/service_passwords
    $ for service in openstack-image openstack-network openstack-compute openstack-block-storage openstack-ops-database; do
        python bin/make-pw-databag-item.py $service > $service.json
        knife data bag from file -z service_passwords $service.json --secret-file openstack_data_bag_secret
      done

Overview

Here's a list of all data bag entries created during this process:

    $ find data_bags
    data_bags
    data_bags/service_passwords
    data_bags/service_passwords/openstack-compute.json
    data_bags/service_passwords/openstack-network.json
    data_bags/service_passwords/openstack-image.json
    data_bags/service_passwords/openstack-block-storage.json
    data_bags/secrets
    data_bags/secrets/openstack_identity_bootstrap_token.json
    data_bags/secrets/neutron_metadata_secret.json
    data_bags/db_passwords
    data_bags/db_passwords/glance.json
    data_bags/db_passwords/cinder.json
    data_bags/db_passwords/keystone.json
    data_bags/db_passwords/ceilometer.json
    data_bags/db_passwords/neutron.json
    data_bags/db_passwords/heat.json
    data_bags/db_passwords/nova.json
    data_bags/db_passwords/horizon.json
    data_bags/user_passwords
    data_bags/user_passwords/mysqlroot.json
    data_bags/user_passwords/guest.json
    data_bags/user_passwords/admin.json
