1. set envrionment 

source admin.rc
openstack quota set --instance 20 admin

2. check v3 identiy domain
openstack --os-identity-api-version 3 domain list