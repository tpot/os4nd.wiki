# Install OS

To start installing OpenStack we must have a base server that's running a supported operating system and an appropriate kernel.  This guide will be using Ubuntu 12.04 (Precise) LTS and a back-ported kernel from the next Ubuntu LTS released, 14.04 (Trusty).

Install a Precise server using your favourite install method (CD, PXE, floppies).  At the time of writing the latest release is 12.04.5.  Download ISO images for Ubuntu Precise using these links:

* [full server install](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-server-amd64.iso)
* [minimal network install](http://archive.ubuntu.com/ubuntu/dists/precise-updates/main/installer-amd64/current/images/netboot/mini.iso)

Some tips at this stage are appropriate:

* If you are on the wrong end of a slow network link you might like to consider installing and using a caching HTTP proxy on a local machine.  This really speeds up subsequent installs if you mess something up during the initial install.
* Configure the OS using LVM and leave a big chunk of space free in a volume group.  This will be useful later if you would like to experiment with the OpenStack block storage service.
* Since we will be mucking about with networking post-install, it's sometimes useful to have a local console available for recovery purposes.  A spare monitor and keyboard can be handy to avoid a reinstall after you accidentally lock yourself out remotely.

# Update and install extra software

After installing the server please make sure to apply any updates to the base operating system.  For LTS releases like precise that are reaching the middle of their support lifetime, updates are usually only made for high-impact bugs such as security vulnerabilities, severe regressions and data loss bugs.  It's therefore important to consider applying any updates in LTS releases.  Apply updates using the following command:

    $ sudo apt-get update && sudo apt-get upgrade -y

The Ubuntu cloud team maintains a separate package repository for OpenStack and its dependencies for Ubuntu LTS server releases.  To install a supported version of OpenStack on our server we must add this repository.  Add this repository to your server using the following command:

    $ sudo apt-get install python-software-properties -y
    $ sudo apt-add-repository -y cloud-archive:icehouse

# Install a modern kernel

Finally, we will need to install a more recent kernel.  In particular a particular package, openvswitch, used by OpenStack requires a kernel module that are only present in more modern Linux kernels.  We will install the kernel from the next LTS releases, 14.04.  At the time of writing the back ported kernel is 3.13.0.  

    $ sudo apt-get install linux-image-generic-lts-trusty -y

A reboot at this point is required to activate the new kernel.

    $ sudo reboot

***
Next step: [Installing OpenStack Icehouse using Chef](https://github.com/tpot/os4nd/wiki/Installing-OpenStack-Icehouse-using-Chef)