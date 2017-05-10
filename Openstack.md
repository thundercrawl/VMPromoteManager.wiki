1. set envrionment 

source admin.rc
openstack quota set --instance 20 admin

2. check v3 identiy domain
openstack --os-identity-api-version 3 domain list


3.install devstack, add local.conf


[[local|localrc]]
FLOATING_RANGE=192.168.1.224/27
FIXED_RANGE=10.11.12.0/24
FIXED_NETWORK_SIZE=256
ADMIN_PASSWORD=passw0rd


4.if the devstack failed because dependency
use easy_install to add the dependency
easy_install decorator==3.4.0
DATABASE_PASSWORD=passw0rd
RABBIT_PASSWORD=passw0rd
SERVICE_PASSWORD=passw0rd
HOST_IP=9.37.201.216
SCREEN_LOGDIR=/opt/stack/logs
LOGFILE=/opt/stack/stack.sh.log
~
