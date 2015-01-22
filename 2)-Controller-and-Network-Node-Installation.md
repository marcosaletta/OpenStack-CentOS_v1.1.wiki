# Controller node installation  
  
## MySQL installation/configuration  

To install `mysql-python` and `mysql-server`  
```  
yum install MySQL-python.x86_64  
yum install mysql-server.x86_64  
``` 
If the request for the password of root doesn't start during the installation use  
`service mysqld start`  
to start the service and then 
`/usr/bin/mysql_secure_installation`  
to set the password. The first time you use this command, obviously, there wont be any password set, so press enter at the first question.  
The next question is `Set root password?`, so replay yes and chose the root's password for the database.  
It's recommended to chose something strong and different for the system's one.  
Replay "yes" to all the others.   
  
##RabbitMQ  
  
To install the messages broker `RabbitMQ`  
`yum install --enablerepo=epel rabbitmq-server.noarch`  
Start the service  
`service rabbitmq-server start`  
and than change the password  
`rabbitmqctl change_password guest $RABBIT_PASS`  
where $RABBIT_PASS is a suitable password for the service.  
  
##Install Identity service (Keystone)  
Ton install `Keystone` and `python-keystone` python libraries  
```  
yum install openstack-keystone.noarch  
yum install python-keystone.noarch  
```    
Follow the steps described in the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide for the configuration of the service.  
Remember the the name of the service is `openstack-keystone`, so you have to use this in order to start/stop/restart the service  
`service openstack-keystone start`  
  
If you want to set up the cron for the expired tokens edit the `/etc/crontab` file adding  
`  33 *  *  *  * /usr/bin/keystone-manage token_flush >/var/log/keystone/keystone-tokenflush.log`   
  
   

