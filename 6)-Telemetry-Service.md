# Install the Telemetry service on the controller node  
  
To install `ceilometer` on the controller node  
```  
sudo yum install -y openstack-ceilometer-api.noarch  
sudo yum install -y openstack-ceilometer-central.noarch  
sudo yum install -y openstack-ceilometer-collector.noarch  
sudo yum install -y openstack-ceilometer-notification.noarch  
sudo yum install -y openstack-ceilometer-alarm.noarch  
sudo yum install -y python-ceilometerclient.noarch  
```  
  
To install `mongodb`, following the instructions in [mongodb-installation](http://docs.mongodb.org/manual/tutorial/install-mongodb-on-red-hat/) you need to create first the `/etc/yum.repos.d/mongodb-org-3.0.repo` like this:  
```  
[mongodb-org-3.0]
name=MongoDB Repository
baseurl=http://repo.mongodb.org/yum/redhat/$releasever/mongodb-org/3.0/x86_64/
gpgcheck=0
enabled=1  
```    
and the install `mongodb` with  
` yum install -y mongodb-org`  
  
The service after the installation is stopped. To start it use   
`service mongod start`  
After the first start are also generated the files in `/var/lib/mongodb/journal/`.    
  
Since with the instructions above the version of mongo installed is `3.0`, the correct syntax for the creation of `ceilometer` user for the database of the service is  
```
# mongo --host $CONTROLLER_PUBLIC_IP --eval '
db = db.getSiblingDB("ceilometer");
db.createUser({user: "ceilometer", pwd: "$CEILOMETER_DBPASS", roles: [ "readWrite", "dbAdmin" ]})'  
```
instead if `db.addUser`.  

  
    
  