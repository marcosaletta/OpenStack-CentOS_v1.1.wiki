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
  
To install `mongodb`    
`sudo yum install -y mongodb-server.x86_64` 
  
