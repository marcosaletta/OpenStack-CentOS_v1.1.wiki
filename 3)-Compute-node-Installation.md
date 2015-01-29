## Install the Compute packages  
    
To install `nova-compute` on all compute nodes  
`sudo yum install openstack-nova-compute`  
 
**NOTE** The configuration file `/etc/nova/nova-compute.conf` doesn't exits on CentOS. Search for `[libvirt]` in `/etc/nova/nova.conf` and edit  
```  
[libvirt]
...
virt_type = qemu  
```  
