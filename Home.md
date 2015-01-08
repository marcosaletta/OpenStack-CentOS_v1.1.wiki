# Openstack Installation Guide for CentOS (ref. ver. 6.6)  
  
**NOTE** This text is complementary for the guide of [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) if you are using `CentoOS` instead of `Ubuntu`.
Please refere to the link above for all the steps of the configuration. In this text are only reported points where a "translation" for `CentOS` is needed.   
  
## General Configurations  

As is described in the guide [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration), the configuration of at least two network interfaces is needed.  
In CentOS the configuration files for the network interfaces are in  
`vi /etc/sysconfig/network-scripts/`  
An example for a static configuration looks like this:  
`NETMASK=255.255.255.0`  
`HWADDR=02:00:0a:0a:14:05`  
`BOOTPROTO=static`  
`IPADDR=10.10.20.5`  
`ONBOOT=yes`  
`NETMASK`, `IPADDR` and  `HWADDR` are network dependent.  
  
To simplify the recognition of different nodes edit the `HOSTNAME` field  in the `/etc/sysconfig/network`, in order to change the name on the screen. The modification will be set at the next reboot.      
  
Make sure that ntp is installed (as described also in the guide) and has the right servers addresses for your environment in the `/etc/ntp.conf` file. In case of changes, restart the ntp service:  
`service ntpdate restart`  
 
Before going on update the system using:  
`yum update`
     
To install the required `python-mysqldb`:    
`yum install MySQL-python.x86_64`  
  
To install `epel` repository (if CentOS version is 6):  
`su -c 'rpm -Uvh http://download.fedoraproject.org/pub/epel/6/i386/epel-release-6-8.noarch.rpm'`  
If the version of CentOS is different please refer to   
[EPEL FAQ](https://fedoraproject.org/wiki/EPEL/FAQ)  
  
To install `icehouse` repository:  
`yum install yum-plugin-priorities`  
`yum install -y http://repos.fedorapeople.org/repos/openstack/openstack-icehouse/rdo-release-icehouse-3.noarch.rpm`  
**NOTE** At `http://repos.fedorapeople.org/repos/openstack/openstack-icehouse/` is available also the versione 4.    
`yum install openstack-utils` (using `-- enablerepo=epel` might be needed).  
