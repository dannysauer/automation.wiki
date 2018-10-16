Say this is your end goal:

```
+-----------machine1--------------+                  +-----machine2-----+
|                                 |                  |                  |
| +--1.0--+          192.168.0.17 |  192.168.0.0/16  | 192.168.0.18     |
| | admin +-------+          eth0 +------------------+ eth0             |
| +-------+       |               |                  |                  |
|                 |               |                  |                  |
| +--2.0---+      |  +--0.1---+   |                  +------------------+
| | master +---------+ virbr0 |   |
| +--------+      |  +--------+   |
|                 |               |
| +--3.0----+     |               |
| | worker0 +-----+               |
| +---------+    10.17.0.0/22     |
|                                 |
+---------------------------------+
```
(credit to http://asciiflow.com/)

We've got three VMs on machine1, connected to a virtual network with IPs in the range 10.17.0.0/22.  The admin node is 10.17.1.0, the, the master node is 10.17.2.0, and the worker node is 10.17.3.0.  The vibr0 interface is 10.17.0.1, and is configured as a bridge device.  Machine1 is on a 192.168.0.0 class C network with en ethernet interface assigned IP address 192.168.0.17, and machine2 is on the same network with address 192.168.0.18.  Both physical machines are in the same broadcast domain (so, hooked up to the same switch or similar - they can directly reach each other without a separate router).

The first step is to build the first three nodes.  That's pretty simple with the caasp-kvm script.  Or with caasp-devenv, which just runs caasp-kvm.  The critical piece here is that the virtual network is configured with the forwarding mode as "routed", not the default "nat".  When using routed mode, the source IPs of the VMs are left unchanged when they exit the bridge device.  Terraform will do this for you if you do this:
```
sauer@lightning:~/kubic.local/automation/caasp-kvm$ grep route ./terraform.tfvars
net_mode = "route"
```
If you're setting up networking yourself, this is what the XML looks like (with the uuid pruned out):
```
sauer@lightning:~/kubic.local/automation/caasp-kvm$ virsh net-dumpxml caasp-dev-net
<network connections='1'>
  <name>caasp-dev-net</name>
  <forward mode='route'/>
  <bridge name='virbr0' stp='on' delay='0'/>
  <mac address='52:54:00:1b:f2:e1'/>
  <domain name='devenv.caasp.suse.net'/>
  <ip family='ipv4' address='10.17.0.1' prefix='22'>
    <dhcp>
      <range start='10.17.0.2' end='10.17.3.254'/>
    </dhcp>
  </ip>
</network>
```
I think if you leave the `mac` out, a random one will be assigned.  The important part is the `forward mode`.  This will create a virtual network on vibr0, assign the first address in the network to vibr0, and start up a DHCP server on any devices connected to that network.  The bridge device can be thought of as a switch with a management interface.  Libvirt will also start up a DHCP server listening on that management interface.

Having edited the tfvars file, spin up the cluster using `automation/caasp-kvm/caasp-kvm --build -m 1 -w 1` or using whatever other crazy mechanism you'd prefer.  Do not bootstrap.

Now there's the problem of building a physical machine.  One way to do that would be to build a VM with a direct network address and migrate it to qemu running on the VM.  If you're going to be testing GPU support, then you'd also alter the VM configuration to pass the PCI device through to the VM, which means running the physical host headless (since it couldn't use the video card any more).  But that sounds like work.  Easier to just install on the physical hardware.

You can run the bare metal installation script on a VM, and configure your network's DHCP server to point machine2's MAC address at the provisioning VM.  But that also sounds hard.

The easiest way is to boot the system using appropriate installation media, and configure using the cluster's autoyast config.  Interrupt the boot process, and add in `autoyast=http://10.17.1.0/autoyast` on the installer command line.  Then continue to boot.

But wait, how will the machine be able to reach 10.17.1.0?  There's a routing problem here.  There are a few possible solutions, none of which are trivial.  All of them involve adding a route to 10.17.0.0/22 via 192.168.0.17.

On my network, I use the ISC dhcp server.  So it's possible to add a static route to individual machines.  The config for a host named helium looks like:
```
        host helium {
                option host-name "helium";
                hardware ethernet bc:ae:c5:89:e6:0e;
                option rfc3442-classless-static-routes 22, 10,17,0,0, 192,168,0,17
                option ms-classless-static-routes      22, 10,17,0,0, 192,168,0,17
                }
```

Another way to do this is to simply set 192.168.0.17 as the default router for this new machine.  That can be done on the kernel command line as well, using the `ip` command line parameter.  The format is `ip=<client-ip>:<server-ip>:<gw-ip>:<netmask>:<hostname>:<device>:<autoconf>:<dns0-ip>:<dns1-ip>:<ntp0-ip>`  So, if you just add `ip=::192.168.0.17` to the kernel command line, that'll override the router and keep .

Note: the above doesn't work.  So don't do that. :/