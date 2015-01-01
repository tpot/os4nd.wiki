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

Let's download an environment-specific configuration file for our single-node installation and store it locally:

    $ sudo apt-get install -y curl
    $ curl https://gist.githubusercontent.com/tpot/62a4a1fe80c9efdadc05/raw/85806013fc72b301e7ceab9d8c4834fae516bcce/allinone-physical-host.json \
        > environments/allinone-physical-host.json

Finally run the Chef client program to install OpenStack on the node.  We're specifying the Chef environment downloaded in the previous paragraph to install in a virtual machine host and have an all-in-one installation, that is every service required for OpenStack compute-as-a-service on a single server.  This command may take 10-15 minutes to complete depending on disk and network speed.

    $ sudo chef-client -z -E allinone-physical-host -o 'role[allinone-compute]'

***

Previous step: [Provisioning a base server](https://github.com/tpot/os4nd/wiki/Provisioning-a-base-server)<br>
Next step: [Local testing](https://github.com/tpot/os4nd/wiki/Configure-demo-user-and-test-local-virtual-machines)