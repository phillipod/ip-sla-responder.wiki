Installation
============

Prerequisites
-------------
To install this software, you are going to need a C compiler, librt.so, libpcap.so and Make.

You can choose whether your setup uses VLANs or not, by removing the -DHAS_VLAN=1 from Makefile. If this is removed, it will not support or require 802.1q encapsulation. 

Note that for this to work in virtual machine, you probably will want to compile it without vlan support, and use it in [routed mode](wiki/usage#routed_mode).

Compiling
---------
To compile, just say 'make', and it'll do it's magic. It shouldn't emit warnings or errors. If it does, please [open an issue](../issues).

Installing
----------
To use this software you will have to run it as root, setuid root or give it CAP_NET_RAW and CAP_NET_ADMIN privileges. 