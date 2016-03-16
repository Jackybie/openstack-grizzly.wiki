1. install glance service
apt-get update
apt-get install glance

2.config glance service by mysql
root@controller:~# MYSQL_ROOT_PASS=openstack
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "CREATE DATABASE glance;"
root@controller:~# MYSQL_GLANCE_PASS=openstack
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'localhost' IDENTIFIED BY '${MYSQL_GLANCE_PASS}';"
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "GRANT ALL PRIVILEGES ON glance.* TO 'glance'@'%' IDENTIFIED BY '${MYSQL_GLANCE_PASS}';"

root@controller:~# MYSQL_DB_PASS=openstack
root@controller:~# sed -i "s,^sql_connection.*,sql_connection = mysql://glance:${MYSQL_DB_PASS}@172.16.0.200/glance," /etc/glance/glance-{registry,api}.conf

root@controller:~# stop glance-registry
glance-registry stop/waiting
root@controller:~# start glance-registry
glance-registry start/running, process 2074
root@controller:~# stop glance-api
glance-api stop/waiting
root@controller:~# start glance-api
glance-api start/running, process 2082

root@controller:~# glance-manage version_control 0
root@controller:~# glance-manage db_sync

3. config glance service by keystone
vi /etc/glance/glance-api-paste.ini
[filter:authtoken]
paste.filter_factory = keystoneclient.middleware.auth_token:filter_factory
delay_auth_decision = true
admin_tenant_name = service
admin_user = glance
admin_password = glance

vi /etc/glance/glance-api.conf
[keystone_authtoken]
auth_host = 172.16.0.200
auth_port = 35357
auth_protocol = http
admin_tenant_name = service
admin_user = glance
admin_password = glance

[paste_deploy]
# Name of the paste configuration file that defines the available pipelines
config_file = /etc/glance/glance-api-paste.ini

# Partial name of a pipeline in your paste configuration file with the
# service name removed. For example, if your paste section name is
# [pipeline:glance-api-keystone], you would configure the flavor below
# as 'keystone'.
flavor=keystone

 vi /etc/glance/glance-registry-paste.ini
[filter:authtoken]
paste.filter_factory = keystoneclient.middleware.auth_token:filter_factory
token:filter_factory
admin_tenant_name = service
admin_user = glance
admin_password = glance

 vi /etc/glance/glance-registry.conf
[keystone_authtoken]
auth_host = 172.16.0.200
auth_port = 35357
auth_protocol = http
admin_tenant_name = service
admin_user = glance
admin_password = glance


[paste_deploy]
# Name of the paste configuration file that defines the available pipelines
config_file = /etc/glance/glance-registry-paste.ini

# Partial name of a pipeline in your paste configuration file with the
# service name removed. For example, if your paste section name is
# [pipeline:glance-registry-keystone], you would configure the flavor below
# as 'keystone'.
flavor=keystone




