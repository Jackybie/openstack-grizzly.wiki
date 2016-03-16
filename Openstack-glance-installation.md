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

4. manage glance images
root@controller:~# export OS_TENANT_NAME=cookbook
root@controller:~# export OS_USERNAME=admin
root@controller:~# export OS_PASSWORD=openstack
root@controller:~# export OS_AUTH_URL=http://172.16.0.200:5000/v2.0
root@controller:~# export OS_NO_CACHE=1

wget http://uec-images.ubuntu.com/precise/current/precise-server-cloudimg-amd64-disk1.img

root@controller:~# glance image-create --name 'Ubuntu 12.04 x86_64 Server' --disk-format=qcow2 --container-format=bare --public < precise-server-cloudimg-amd64-disk1.img
+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | 477e34118602186713ee532c9c3b613d     |
| container_format | bare                                 |
| created_at       | 2016-03-16T11:26:15                  |
| deleted          | False                                |
| deleted_at       | None                                 |
| disk_format      | qcow2                                |
| id               | 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 |
| is_public        | True                                 |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | Ubuntu 12.04 x86_64 Server           |
| owner            | None                                 |
| protected        | False                                |
| size             | 263913984                            |
| status           | active                               |
| updated_at       | 2016-03-16T11:26:17                  |
+------------------+--------------------------------------+

root@controller:~# glance image-list
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+
| ID                                   | Name                       | Disk Format | Container Format | Size      | Status |
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+
| 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 | Ubuntu 12.04 x86_64 Server | qcow2       | bare             | 263913984 | active |
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+
root@controller:~# glance image-show 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5
+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | 477e34118602186713ee532c9c3b613d     |
| container_format | bare                                 |
| created_at       | 2016-03-16T11:26:15                  |
| deleted          | False                                |
| disk_format      | qcow2                                |
| id               | 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 |
| is_public        | True                                 |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | Ubuntu 12.04 x86_64 Server           |
| protected        | False                                |
| size             | 263913984                            |
| status           | active                               |
| updated_at       | 2016-03-16T11:26:17                  |
+------------------+--------------------------------------+

glance image-delete IMAGE_ID
glance image-list

root@controller:~# glance image-update 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 --is-public True
+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | 477e34118602186713ee532c9c3b613d     |
| container_format | bare                                 |
| created_at       | 2016-03-16T11:26:15                  |
| deleted          | False                                |
| deleted_at       | None                                 |
| disk_format      | qcow2                                |
| id               | 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 |
| is_public        | True                                 |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | Ubuntu 12.04 x86_64 Server           |
| owner            | None                                 |
| protected        | False                                |
| size             | 263913984                            |
| status           | active                               |
| updated_at       | 2016-03-16T11:31:45                  |
+------------------+--------------------------------------+

Register remote storage images
root@controller:~# export OS_TENANT_NAME=cookbook
root@controller:~# export OS_USERNAME=admin
root@controller:~# export OS_PASSWORD=openstack
root@controller:~# export OS_AUTH_URL=http://172.16.0.200:5000/v2.0
root@controller:~# export OS_NO_CACHE=1

root@controller:~# glance image-create --name 'Ubuntu 12.04 x86_64 Server' --disk-format=qcow2 --container-format=bare --public --location  http://webserver/precise-server-cloudimg-amd64-disk1.img
+------------------+--------------------------------------+
| Property         | Value                                |
+------------------+--------------------------------------+
| checksum         | None                                 |
| container_format | bare                                 |
| created_at       | 2016-03-16T11:40:10                  |
| deleted          | False                                |
| deleted_at       | None                                 |
| disk_format      | qcow2                                |
| id               | 4ad17222-747e-4445-a9d9-734f1cb3d0c9 |
| is_public        | True                                 |
| min_disk         | 0                                    |
| min_ram          | 0                                    |
| name             | Ubuntu 12.04 x86_64 Server           |
| owner            | None                                 |
| protected        | False                                |
| size             | 0                                    |
| status           | active                               |
| updated_at       | 2016-03-16T11:40:10                  |
+------------------+--------------------------------------+

6. share images between tenants

root@controller:~# keystone tenant-list
+----------------------------------+----------+---------+
|                id                |   name   | enabled |
+----------------------------------+----------+---------+
| 898d6c8076bf445ea32e2ab881a6a951 |  admin   |   True  |
| 8791c6f5b97f4d268559d18cfc1d1b5c | cookbook |   True  |
| 1f0d5094bf15427f9d4cdfb3bf78fa9a | service  |   True  |
+----------------------------------+----------+---------+
root@controller:~# glance image-list
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+
| ID                                   | Name                       | Disk Format | Container Format | Size      | Status |
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+
| 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 | Ubuntu 12.04 x86_64 Server | qcow2       | bare             | 263913984 | active |
| 4ad17222-747e-4445-a9d9-734f1cb3d0c9 | Ubuntu 12.04 x86_64 Server | qcow2       | bare             |           | active |
+--------------------------------------+----------------------------+-------------+------------------+-----------+--------+

glance member-create 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 8791c6f5b97f4d268559d18cfc1d1b5c



root@controller:~# keystone tenant-list
+----------------------------------+----------+---------+
|                id                |   name   | enabled |
+----------------------------------+----------+---------+
| 898d6c8076bf445ea32e2ab881a6a951 |  admin   |   True  |
| 8791c6f5b97f4d268559d18cfc1d1b5c | cookbook |   True  |
| 1f0d5094bf15427f9d4cdfb3bf78fa9a | service  |   True  |
+----------------------------------+----------+---------+
root@controller:~# glance member-list --tenant-id 8791c6f5b97f4d268559d18cfc1d1b5c
+--------------------------------------+----------------------------------+-----------+
| Image ID                             | Member ID                        | Can Share |
+--------------------------------------+----------------------------------+-----------+
| 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 | 8791c6f5b97f4d268559d18cfc1d1b5c |           |
+--------------------------------------+----------------------------------+-----------+


root@controller:~# glance member-list --image-id 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5
+--------------------------------------+----------------------------------+-----------+
| Image ID                             | Member ID                        | Can Share |
+--------------------------------------+----------------------------------+-----------+
| 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 | 8791c6f5b97f4d268559d18cfc1d1b5c |           |
+--------------------------------------+----------------------------------+-----------+
root@controller:~# glance member-list --tenant-id 8791c6f5b97f4d268559d18cfc1d1b5c
+--------------------------------------+----------------------------------+-----------+
| Image ID                             | Member ID                        | Can Share |
+--------------------------------------+----------------------------------+-----------+
| 42efea80-ce86-4a39-b25d-f4c2b2c4c2f5 | 8791c6f5b97f4d268559d18cfc1d1b5c |           |





