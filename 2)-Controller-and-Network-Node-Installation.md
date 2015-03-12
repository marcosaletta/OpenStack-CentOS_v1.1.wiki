# Controller node installation  
  
## MySQL installation/configuration  

To install `mysql-python` and `mysql-server`  
```  
yum install -y MySQL-python.x86_64  
yum install -y mysql-server.x86_64  
``` 
If the request for the password of root doesn't start during the installation use  
`service mysqld start`  
to start the service and then 
`/usr/bin/mysql_secure_installation`  
to set the password. The first time you use this command, obviously, there wont be any password set, so press enter at the first question.  
The next question is `Set root password?`, so replay yes and chose the root's password for the database.  
It's recommended to chose something strong and different for the system's one.  
Replay "yes" to all the others.   
To configure mysql using the my.conf file, as described in the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide, remember that the file is directly in `/etc/my.conf`  
  
##RabbitMQ  
  
To install the messages broker `RabbitMQ`  
`yum install -y --enablerepo=epel rabbitmq-server.noarch`  
Start the service  
`service rabbitmq-server start`  
and than change the password  
`rabbitmqctl change_password guest $RABBIT_PASS`  
where $RABBIT_PASS is a suitable password for the service.  
  
##Install Identity service (Keystone)  
Ton install `Keystone` and `python-keystone` python libraries  
```  
yum install -y openstack-keystone.noarch  
yum install -y python-keystone.noarch  
```    
Follow the steps described in the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide for the configuration of the service.  
Remember the the name of the service is `openstack-keystone`, so you have to use this in order to start/stop/restart the service  
`service openstack-keystone start`  
  
If you want to set up the cron for the expired tokens edit the `/etc/crontab` file adding  
`  33 *  *  *  * /usr/bin/keystone-manage token_flush >/var/log/keystone/keystone-tokenflush.log`   
  
Follow all the instructions in the Prisma guide.  
If you are getting errors trying to use  
'keystone --os-username=admin --os-password=$ADMIN_PASS --os-auth-url=http://controller:35357/v2.0 token-get'  
to verify the installation, check the errors and the log file in `/var.log/keystone/keystone.log`  
If the error is about identification (`HTTP 500`) and in the log there are warning and errors related to token and `wsgi`, you colud try to check in the `[token]` section of `/etc/keystone/keystone.conf` for  
```  
expiration=3600  
provider=keystone.token.providers.uuid.Provider  
driver=keystone.token.backends.sql.Token
```
and set them if are commented.    
  
## Install Image service (Glance)  
To install `glance`  
```  
sudo yum install -y openstack-glance.noarch  
yum install -y python-glanceclient.noarch  
```  
  
If you need to install the python client for ceph during his configuration as backend  
`sudo yum install -y python-ceph.x86_64`  
**NOTE** To check where glance has put an image try:
```  
#mysql -h localhost -u root -p
mysql> use glance;
mysql> select value from image_locations where image_id="your image ID";  
```  
using the `ID` taken from `glance image-list`  
   
##Install Compute service (Nova)  
  
To install all the packages for the computer service on the controller node  
```
sudo yum install -y openstack-nova-api.noarch     
sudo yum install -y openstack-nova-cert.noarch
sudo yum install -y openstack-nova-conductor.noarch
sudo yum install -y openstack-nova-consolle.noarch
sudo yum install -y openstack-nova-scheduler.noarch
sudo yum install -y python-novaclient.noarch   
```  
Use those names when you need to start/stop/restart the services.  
  
## Install the Networking service  
  
To install `Neutron`, after the creation of the database and keystone user
```  
sudo yum install -y openstack-neutron.noarch  
sudo yum install -y openstack-neutron-ml2.noarch  
sudo yum install -y python-neutronclient  
```    
  
**WARNING** It's possibile to run across an issue trying to start or restart the `neutron-server` for the first time.  
The lack of a configuration files makes the service unable to start, so the command 
`service neutron-server status`  
returns  
`neutron is stopped`  
and   
`service neutron-server start`  
returns nothing.  
The problems in the lack of one of the configuration files required in the `configs` section of `/etc/init.d/neutron-server`.  
The file is `/etc/neutron/plugin.ini`, so you need to create it  
`touch /etc/neutron/plugin.ini`  
If you run in to this problems try to use `$?` after `service neutron-server start` to search the error in the `/etc/init.d/neutron-server` and identify witch is the cause.  
  
To install `neutron-plugin-openvswitch-agent`, `neutron-l3-agent` and `neutron-dhcp-agent`, as described on the Prisma guide, you have only to  
`sudo yum install openstack-neutron-openvswitch.noarch`  
the other packages are already installed.  
After the configurations of `metadata`, `L3` and `DHCP` plugins you have to start `openvswitch` and `neutron-openvswitch-agent`  
`service openvswitch start`  
`service neutron-openvswitch-agent start`    
  
## Creation of bridges  
  
After `Neutron` you have to configure the `OpenVSwitch` service.  
Before move on make sure that you ave installed `bridge-utils`  
`sudo yum install bridge-utils`  
  
In the `/etc/sysconfig/network-scripts/` folder edit the `ifcfg-eth0` file like 
```  
DEVICE="eth0"
BOOTPROTO="dhcp"
NM_CONTROLLED="NO"
ONBOOT="yes"
BRIDGE="br-ext"  
```  
In the same folder create the file `ifcfg-br-ext` in order to create a bridge  
```  
DEVICE=br-ext
TYPE=Bridge
ONBOOT=yes
BOOTPROTO=dhcp
DELAY=0  
```  
Then restart the `network` service  
`service network restart`  
Note that you might loose connectivity.  
  
**NOTE** This procedure is quite different from the one described in the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide.  
The bridge `br-ext` will be create and coupled to `eth0` by the configuration files `ifcfg-*`, so   
```  
ovs-vsctl add-br br-ext  
ovs-vsctl add-port br-ext eth0  
```  
are not needed.    
  
**NOTE** To use `nat`  
in `/etc/sysctl.conf` set  
`net.ipv4.ip_forward = 1`    
and do      
`sysctl -p /etc/sysctl.conf`      
Than you can use `iptables` and `masquerade`  
`iptables -t nat -A POSTROUTING -o $ext-interface -j MASQUERADE`  
where `$ext-interface` is the name of the interface for the external network (for example `eth0`).  
If you have set the bridge as described above, you have to use the name of the bridge.    
    
  
## Install the dashboard (Horizon)  
To install `Horizon`  
```  
sudo yum install httpd  
sudo yum install memcached.x86_64  
sudo yum install mod_wsgi.x86_64  
sudo yum install openstack-dashboard.noarch  
```  
  
**Note** The configuration file for `memcached` is in  
`/etc/sysconfig/memcached`  
In this file add 
`OPTIONS="-l 127.0.0.1"`  
Check if the `CACHES['default']['LOCATION']` in `/etc/openstack-dashboard/local_settings.py` match with the values in `/etc/sysconfig/memcached`.  
Restart the `httpd` and `memcached` services  
```
service httpd restart  
service memcached restart
```  
Now you can access the dashboard from  
`http://node-name/dashboard`  
were `node-name` in the name that you have specified in the `OPENSTACK-HOST` field in `/etc/openstack-dashboard/local_settings`.  
Use the hostname of the node on the pubblic network if you want to reach the node from outside.
 
   
    