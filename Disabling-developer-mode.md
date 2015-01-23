Developer mode is useful for getting started quickly, but it's pretty insecure and for a more serious installation of OpenStack you will need to create randomised credentials for various accounts.

# Generating a data bag secret

Chef uses something called encrypted data bags to manage data values such as passwords or API tokens.  By encrypting credentials we can then check the encrypted files into git and manage this data.

    $ openssl rand -base64 512 | tr -d '\r\n' > openstack_data_bag_secret

This secret needs to be copied to the system that runs Chef.  In the case of our single-node server we just copy the file to /etc/chef.

    $ sudo mkdir -p /etc/chef
    $ sudo cp openstack_data_bag_secret /etc/chef

Let's start creating a random password for the mysql root user and store it in the users data bag:

    $ mkdir -p data_bags/users
    $ python bin/make-pw-databag-item.py mysqlroot > mysqlroot.json
    $ knife data bag from file -z users mysqlroot.json --secret-file openstack_data_bag_secret

This command creates a file in the data_bags directory containing the encrypted data:

    $ cat data_bags/users/mysqlroot.json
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