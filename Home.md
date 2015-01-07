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
`NETMASK', `IPADDR` and  `HWADDR` are network dependent.  
 