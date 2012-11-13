Using responder
===============

Connected mode
--------------

In connected mode, the responder acts as if the IP address was configured on your box. Depending on your compilation, you can use VLANs or not (virtual machine users probably want to use routed). You can configure up to 4096 VLANs, but you have to use **same** network in each VLAN, as the software can only respond with one IP and MAC address. This makes sense if you use separate VRF's per VLAN to avoid duplicate IP problems. 

Routed mode
-----------
In routed mode, you can configure a host route for the virtual IP towards your server. The program then takes care of replying to any packets sent to the target IP. 

Notes
-----
In no circumstances should you configure the IP address on your server. This will break things.

If you are using 8021q in linux and have VLANs configured on your server, you have to add each VLAN with vconfig to the system. Linux configured software/hardware filter to keep out unconfigured vlans. 

For best performance you are encouraged to setup dedicated ethernet interface with no vlans or IP address configured for this. If you are using routed mode, you can configure the link ip address on the interface. 