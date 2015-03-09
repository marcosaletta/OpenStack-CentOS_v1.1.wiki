# Openstack Installation Guide for CentOS (ref. ver. 6.6)  
  
**NOTE** This text is complementary for the guide of [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) if you are using `CentoOS` instead of `Ubuntu`.
Please refere to the link above for all the steps of the configuration. In this text are only reported points where a "translation" for `CentOS` is needed.   
  
## General Configurations  

As is described in the guide [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration), the configuration of at least two network interfaces is needed.  
In CentOS the configuration files for the network interfaces are in  
`vi /etc/sysconfig/network-scripts/`  
An example for a static configuration looks like this:  
```
NETMASK=255.255.255.0  
HWADDR=02:00:0a:0a:14:05  
BOOTPROTO=static  
IPADDR=10.10.20.5  
ONBOOT=yes
```  
`NETMASK`, `IPADDR` and  `HWADDR` are relative to your environment.  
  
**NOTE** To avoid problems in the installation of `Ceph` that will follow, edit the `HOSTNAME` field  in the `/etc/sysconfig/network` file using the name of the node in the public network. The modification will be set at the next reboot.      
  
Make sure that `ntp` is installed (as described also in the guide) and has the right servers addresses for your environment in the `/etc/ntp.conf` file. In case of changes, restart the ntp service:  
`service ntpdate restart`  
 
Before going on update the system using:  
`yum update`
     
To install the required `python-mysqldb`:    
`yum install MySQL-python.x86_64`  
  
To install `epel` repository (if CentOS version is 6):   
```  
wget http://dl.fedoraproject.org/pub/epel/6/x86_64/epel-release-6-8.noarch.rpm
sudo rpm -Uvh epel-release-6*.rpm  
```    
If the version of CentOS is different please refer to   
[EPEL FAQ](https://fedoraproject.org/wiki/EPEL/FAQ)  
  
To install `icehouse` repository:  
`yum install yum-plugin-priorities`  
`yum install -y http://repos.fedorapeople.org/repos/openstack/openstack-icehouse/rdo-release-icehouse-3.noarch.rpm`  
**NOTE** At `http://repos.fedorapeople.org/repos/openstack/openstack-icehouse/` is available also the version 4.    
`yum install openstack-utils` (using `-- enablerepo=epel` might be needed).  
  
## Ceph Installation  
To install `Ceph` on the three nodes there are some differences with respect to the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide.  
First you need to edit (create) the file `/etc/yum.repos.d/ceph.repo` as `ceph` user  
`sudo vi /etc/yum.repos.d/ceph.repo`  
with  
```
[ceph-noarch]  
name=Ceph noarch packages  
baseurl=http://ceph.com/rpm-{ceph-release}/{distro}/noarch  
enabled=1  
gpgcheck=1  
type=rpm-md  
gpgkey=https://ceph.com/git/?p=ceph.git;a=blob_plain;f=keys/release.asc
```  
for add the package to your repository, where you have to replace `ceph-release` with `firefly` and `distro` with `el6` (if using CentOS 6).  
These instructions and those that follow are taken from the [Ceph-Preflight](http://ceph.com/docs/master/start/quick-start-preflight/) guide.  
Than update your repository and install `ceph-deploy`:  
`sudo yum update && sudo yum install ceph-deploy`  
Check also that `openssh-server` in installed.  
Edit (create) on the controller node, as ceph user, the `~/.ssh/config` file as follow:  
```
Host node01  
   Hostname node01  
   User ceph  
Host node02  
   Hostname node02  
   User ceph  
Host node03  
   Hostname node03  
   User ceph
```   
and set the permissions ad `chmod 600 ~/.ssh/config`.    
Make sure that the names of the nodes in this file are consistent with your environment.   
Befor proceeding with the ceph's installation is required to disabled `reuiretty` and `selinux`on all nodes.  
To disable `requiretty` you must use  
`sudo visudo`  
and comment with `#` the line  
`Defaults    requiretty`  
 To disable `selinux` use  
`sudo vi /etc/selinux/config`  
and change `SELINUX=enforcing` to `SELINUX=disabled`.  
Now it is possible to proceed with the installation using `ceph-deploy` as described in the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) guide.  
The only difference is the option `--stable firefox` at the end of the command `ceph-deploy`:   
`ceph-deploy install node01 node02 node03 --stable firefly`  
The options force the version of ceph to firefly, to make sure that the newest giant is not installed instead.   
   
Follow the instructions of the [Prisma](https://github.com/pon-prisma/OpenStack-Installation-Guide/wiki/1.-General-Configuration) until you reach the configuration of `OSD` nodes.  
**NOTE** As first instance, as also suggested in [Ceph-Preflight](http://ceph.com/docs/master/start/quick-start-preflight/), it's easiest to use a directory instead of a full volume for the `OSD` daemons. The description of how to use a full volume is shown below.  
In each OSD node create the directory `/var/local/osd#`, where `#` is the number relative to the OSD.  
To prepare the OSDs use   
`ceph-deploy osd prepare {ceph-node}:/path/to/directory`  
as, for example  
`ceph-deploy osd prepare node2:/var/local/osd0 node3:/var/local/osd1`    
Finally, to activate the OSDs  
`ceph-deploy osd activate {ceph-node}:/path/to/directory`  
For example:  
`ceph-deploy osd activate node2:/var/local/osd0 node3:/var/local/osd1`  
If you are getting some authentication problems try first stopping iptables and then copy two keys from the admin node to the OSD nodes:  
```
scp <cluster_name>.client.admin.keyring osd-node-name:/etc/ceph (or your osd-node installation directory)
scp /var/lib/ceph/bootstrap-osd/ceph.keyring osd-node-name:/var/lib/ceph/bootstrap-osd  (create bootstrap-osd direcrory on osd-node if not there) 
```   
From there it's possible to follow again the Prisma guide for the next steps.  
Note that you must use the syntax  
`sudo /etc/init.d/ceph command`  
instead of (for example)  
`sudo restart ceph-osd-all`.  
So, to start, stop an restart the OSD daemons
```
sudo /etc/init.d/ceph stop osd  
sudo /etc/init.d/ceph start osd  
sudo /etc/init.d/ceph restart osd 
```  
  
To use a complete volume instead of a folder the steps are the same.  
So, to delete its partitions table  
`ceph-deploy disk zap {ceph-node}:device-name`  
for example  
`ceph-deploy disk zap node03:vdc`  
and to create the OSD  
`ceph-deploy osd create {ceph-node}:device-name`  
for example  
`ceph-deploy osd create node03:vdc`  
With `ceph-deploy osd create` you cen prepare OSDs, deploy them to the OSD node(s) and activate them in one step. This command is a convenience method for executing the prepare and activate command sequentially.  
  
To install `ceph-fuse`   
`sudo yum install ceph-fuse.x86_64`  
 
    