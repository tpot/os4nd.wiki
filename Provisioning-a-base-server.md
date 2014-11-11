To start installing OpenStack we must have a base server that's running a supported operating system and an appropriate kernel.  This guide will be using Ubuntu 12.04 (Precise) LTS and a back-ported kernel from the next Ubuntu LTS released, 14.04 (Trusty).

Install a Precise server using your favourite install method (CD, PXE, floppies).  At the time of writing the latest release is 12.04.5.

* [full server install](http://releases.ubuntu.com/12.04/ubuntu-12.04.5-server-amd64.iso)
* [minimal network install](http://archive.ubuntu.com/ubuntu/dists/precise-updates/main/installer-amd64/current/images/netboot/mini.iso)

After installing the server please make sure to apply any updates to the base operating system.  For LTS releases like precise that are reaching the middle of their support lifetime, updates are usually only made for high-impact bugs such as security vulnerabilities, severe regressions and data loss bugs.  It's therefore important to consider applying any updates in LTS releases.  Apply updates using the following command:

    $ sudo apt-get update && sudo apt-get upgrade -y

The Ubuntu cloud team maintains a separate package repository for OpenStack and its dependencies for Ubuntu LTS server releases.  To install a supported version of OpenStack on our server we must add this repository.  Add this repository to your server using the following command:

    $ sudo apt-get install python-software-properties -y
    $ sudo apt-add-repository -y cloud-archive:icehouse

Finally, we will need to install a more recent kernel.  In particular a particular package, openvswitch, used by OpenStack requires a kernel module that are only present in more modern Linux kernels.  We will install the kernel from the next LTS releases, 14.04:

    $ sudo apt-get install linux-image-generic-lts-trusty -y

A reboot at this point is required to activate the new kernel.

    $ sudo reboot
