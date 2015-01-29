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
  
Remember that you have to restart also `openvswitch` service with `neutron-openvswitch-agent` before creating the bridge.
