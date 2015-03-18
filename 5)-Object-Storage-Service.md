# Swift Installation and configuration guide  
  
### Install and configure storage nodes  
  
To install `swift` packages on all compute nodes  
``` 
sudo yum install -y swift  
sudo yum install -y openstack-swift-account.noarch  
sudo yum install -y openstack-swift-object.noarch   
sudo yum install -y openstack-swift-container.noarch   
sudo yum install -y xfsprogs  
```    
  
To create a partion on the disk(s) that you would use for `swift` use  
`fdisk /dev/$disk`  
,where `$disk` is the id of the disk, for example `/dev/sdb/`, and use `n` for create a new primary partition and `w` to save it and exit. 
  
After the definition of disks that are gonna to be used for `swift`, to install `rsync`  
```  
sudo yum install -y rsync
sudo yum install -y xinetd  
```  
To enable `rsync`, instead of using `/etc/default/rsync`, edit `/etc/xinetd.d/rsync` like that  
```  
# default: off
# description: The rsync server is a good addition to an ftp server, as it \
#      allows crc checksumming etc.
service rsync
{
disable= no# change yes to no
flags= IPv6
socket_type= stream
wait= no
user= root
server= /usr/bin/rsync
server_args= --daemon
log_on_failure+= USERID
}  
```  
Than create the `/etc/rsyncd.conf` file.  
  
## Install and configure the proxy node  
  
To install swift on the proxy node   
```  
sudo yum install -y swift  
sudo yum intsall -y openstack-swift-proxy.noarch  
sudo yum install -y python-swiftclient.noarch  
```    
  
Once the `swift proxy` node has been configured and the rings created, on all storages nodes edit  
```  
/etc/swift/account-server.conf  
/etc/swift/container-server.conf  
/etc/swift/object-server.conf
```  
and change   
`bind_ip = 127.0.0.1`  
to  
`bind_ip = 0.0.0.0`  
Then restart all service using  
`swift-init restart all`   
on all nodes.