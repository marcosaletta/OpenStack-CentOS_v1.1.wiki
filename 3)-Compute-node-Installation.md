## Install the Compute packages  
    
To install `nova-compute` on all compute nodes  
`sudo yum install openstack-nova-compute`  
 
**NOTE** The configuration file `/etc/nova/nova-compute.conf` doesn't exits on CentOS. Search for `[libvirt]` in `/etc/nova/nova.conf` and edit  
```  
[libvirt]
...
virt_type = qemu    
```  
Before starting the `neutron-openvswitch-agent` service you have also to start `libvirtd` and `messagebus`   
```  
service libvirtd start  
service messagebus start
service openstack-nova-compute start
```    
  
  
## Install Networking components  
  
To install `neutron` components on compute nodes  
```
sudo yum install openstack-neutron  
sudo yum install openstack-neutron-ml2  
sudo yum install openstack-neutron-openvswitch  
```    
  
Remember that you have to restart also `openvswitch` before `neutron-openvswitch-agent`.  
Following the instructions of the prisma guide restart `openvswitch`   
`service openvswitch restart`  
create the bridge  
`ovs-vsctl add-br br-int`   
then restart `neutron-oprnvswitch-agent`  
`service neutron-openvswitch-agent restart`  
  
## Configure Live Migration  
  
In order to configure live migration change the lines in `/etc/libvirt/libvirtd.con/` as described in the Prisma guide.  
**NOTE** The files `/etc/init/libvirt-bin.conf` and `/etc/default/libvirt-bin` are note presents, so you need only to change the first one. (PUNTO DA CONTROLLARE)  
