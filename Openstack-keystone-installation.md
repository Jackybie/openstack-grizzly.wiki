Openstack keystone installation

1. Install virtualbox and vagrant 
2. create Vagrantfile
root@jkblife:/home/jackie/cookbook# cat Vagrantfile
# _*_ mode: ruby _*_
# vi: set ft=ruby :

nodes = {
  'controller' => [1, 200],
}

Vagrant.configure("2") do |config|
  config.vm.box = "precise64"
  config.vm.box_url = "http://files.vagrantup.com/precise64.box"

  #Forescount NAC workaround
  config.vm.usable_port_range = 2800..2900
  nodes.each do |prefix, (count, ip_start) |
    count.times do |i|
      hostname = "%s" % [prefix, (i+1)]

      config.vm.define "#{hostname}" do |box|
         box.vm.hostname = "#{hostname}.book"
         box.vm.network :private_network, ip:
           "172.16.0.#{ip_start+i}", :netmask => "255.255.0.0"
         box.vm.network :private_network, ip:
           "10.10.0.#{ip_start+i}", :netmask => "255.255.0.0"
         box.vm.network :private_network, ip:
           "192.168.100.#{ip_start+i}", :netmask => "255.255.255.0"

         # Otherwise using VirtualBox
         box.vm.provider :Virtualbox do |vbox|
           # Defaults
           vbox.customize ["modifyvm", :id, "--memory",2048]
           vbox.customize ["modifyvm", :id, "--cpus",1]
         end
       end
    end
 end
end

3. vagrant up controller
4. vagrant ssh controller
5. config Ubuntu Cloud Archive
vagrant@controller:/etc/apt/sources.list.d$ cat grizzly.list
deb  http://ubuntu-cloud.archive.canonical.com/ubuntu precise-proposed/grizzly main
deb http://ubuntu-cloud.archive.canonical.com/ubuntu precise-updates/grizzly main

apt-get -y install ubuntu-cloud-keyring
apt-get update

6. install openstack mysql
MYSQL_ROOT_PASS=openstack
MYSQL_HOST=172.16.0.200
echo "mysql-server-5.5 mysql-server/root_password password $MYSQL_ROOT_PASS" | sudo debconf-set-selections
echo "mysql-server-5.5 mysql-server/root_password_again password $MYSQL_ROOT_PASS" | sudo debconf-set-selections
echo "mysql-server-5.5 mysql-server/root_password seen true" | sudo debconf-set-selections
echo "mysql-server-5.5 mysql-server/root_password_again seen true" | sudo debconf-set-selections

export DEBIAN_FRONTEND=noninteractive
apt-get -q -y install mysql-server
sed -i "s/^bind\-address.*/bind-address = ${MYSQL_HOST}/g" /etc/mysql/my.cnf
service mysql restart
mysqladmin -u root password  ${MYSQL_ROOT_PASS}  ???
mysql -u root --password=${MYSQL_ROOT_PASS} -h localhost -e "GRANT ALL ON *.* to root@\"localhost\" IDENTIFIED BY \"${MYSQL_ROOT_PASS}\" WITH GRANT OPTION;"
mysql -u root --password=${MYSQL_ROOT_PASS} -h localhost -e "GRANT ALL ON *.* to root@\"${MYSQL_ROOT_PASS}\" IDENTIFIED BY \"${MYSQL_ROOT_PASS}\" WITH GRANT OPTION;"
mysql -u root --password=${MYSQL_ROOT_PASS} -h localhost -e "GRANT ALL ON *.* to root@\"%\" IDENTIFIED BY \"${MYSQL_ROOT_PASS}\" WITH GRANT OPTION;"
mysqladmin -uroot -p${MYSQL_ROOT_PASS} flush-privileges

7.  install openstack keystone
apt-get -y install keystone python-keyring
MYSQL_KEYSTONE_PASS=openstack
mysql -uroot -p$MYSQL_ROOT_PASS -e "CREATE DATABASE keystone;"
mysql -uroot -p$MYSQL_ROOT_PASS -e "GRANT ALL PRIVILEGES ON keystone.* TO 'keystone'@'%'"
mysql -uroot -p$MYSQL_ROOT_PASS -e "SET PASSWORD FOR 'keystone'@'%' = PASSWORD('$MYSQL_KEYSTONE_PASS');"
 sed -i "s#^connection.*#connection=mysql://keystone:openstack@172.16.0.200/keystone#" /etc/keystone/keystone.conf
 sed -i "s/^# admin_token.*/admin_token = ADMIN/g" /etc/keystone/keystone.conf
sed -i "s/^#token_format.*/token_format = UUID/g" /etc/keystone/keystone.conf

service keystone restart

apt-get install python-mysqldb
sudo keystone-manage db_sync

8. create tenant
apt-get -y install python-keystoneclient

export ENDPOINT=172.16.0.200
export SERVICE_TOKEN=ADMIN
export SERVICE_ENDPOINT=http://${ENDPOINT}:35357/v2.0


keystone tenant-create --name cookbook --description "Default Cookbook Tenant" --enabled true

root@controller:~# keystone tenant-create --name cookbook --description "Default Cookbook Tenant" --enabled true
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |     Default Cookbook Tenant      |
|   enabled   |               True               |
|      id     | 8791c6f5b97f4d268559d18cfc1d1b5c |
|     name    |             cookbook             |
+-------------+----------------------------------+

keystone tenant-create --name admin --description "Admin Tenant" --enabled true

root@controller:~# keystone tenant-create --name admin --description "Admin Tenant" --enabled true
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |           Admin Tenant           |
|   enabled   |               True               |
|      id     | 898d6c8076bf445ea32e2ab881a6a951 |
|     name    |              admin               |
+-------------+----------------------------------+


root@controller:~# keystone tenant-list
+----------------------------------+----------+---------+
|                id                |   name   | enabled |
+----------------------------------+----------+---------+
| 898d6c8076bf445ea32e2ab881a6a951 |  admin   |   True  |
| 8791c6f5b97f4d268559d18cfc1d1b5c | cookbook |   True  |
+----------------------------------+----------+---------+
9.configure the roles
root@jkblife:/home/jackie/cookbook# vagrant up
Bringing machine 'controller' up with 'virtualbox' provider...
[controller] Clearing any previously set forwarded ports...
[controller] Clearing any previously set network interfaces...
[controller] Preparing network interfaces based on configuration...
[controller] Forwarding ports...
[controller] -- 22 => 2222 (adapter 1)
[controller] Booting VM...
[controller] Waiting for machine to boot. This may take a few minutes...
[controller] Machine booted and ready!
[controller] The guest additions on this VM do not match the installed version of
VirtualBox! In most cases this is fine, but in rare cases it can
prevent things such as shared folders from working properly. If you see
shared folder errors, please make sure the guest additions within the
virtual machine match the version of VirtualBox you have installed on
your host and reload your VM.

Guest Additions Version: 4.2.0
VirtualBox Version: 4.3
[controller] Setting hostname...
[controller] Configuring and enabling network interfaces...
[controller] Mounting shared folders...
[controller] -- /vagrant
[controller] VM already provisioned. Run `vagrant provision` or use `--provision` to force it

vagrant ssh controller
root@jkblife:/home/jackie/cookbook# vagrant ssh controller
Welcome to Ubuntu 12.04 LTS (GNU/Linux 3.2.0-23-generic x86_64)

 * Documentation:  https://help.ubuntu.com/
New release '14.04.4 LTS' available.
Run 'do-release-upgrade' to upgrade to it.

Welcome to your Vagrant-built virtual machine.
Last login: Mon Mar 14 12:35:19 2016 from 10.0.2.2

root@controller:~# export ENDPOINT=172.16.0.200
root@controller:~# export SERVICE_TOKEN=ADMIN
root@controller:~# export SERVICE_ENDPOINT=http://${ENDPOINT}:35357/v2.0

root@controller:~# keystone role-create --name admin
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|    id    | 1f7eda62055e41548777bb8be30c0c72 |
|   name   |              admin               |
+----------+----------------------------------+
root@controller:~# keystone role-create --name Member
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|    id    | 03972033a42e48ef8cf3c3cf1ea5673c |
|   name   |              Member              |
+----------+----------------------------------+
root@controller:~# keystone role-list
+----------------------------------+----------+
|                id                |   name   |
+----------------------------------+----------+
| 03972033a42e48ef8cf3c3cf1ea5673c |  Member  |
| 9fe2ff9ee4384b1894a90878d3e92bab | _member_ |
| 1f7eda62055e41548777bb8be30c0c72 |  admin   |
+----------------------------------+----------+
 10. create user
TENANT_ID=$(keystone tenant-list |awk '/\ cookbook\ / {print $2}')
root@controller:~# keystone user-create --name admin --tenant_id $TENANT_ID --pass $PASSWORD --email root@localhost --enabled true
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |          root@localhost          |
| enabled  |               True               |
|    id    | 35b874deb39744c1a44e89f399d8744a |
|   name   |              admin               |
| tenantId | 8791c6f5b97f4d268559d18cfc1d1b5c |
+----------+----------------------------------+
root@controller:~# keystone role-list |awk '/\ admin\ / {print $2}'
1f7eda62055e41548777bb8be30c0c72
root@controller:~# USER_ID=$(keystone user-list |awk '/\ admin\ / {print $2}')

root@controller:~# keystone user-list |awk '/\ admin\ / {print $2}'
35b874deb39744c1a44e89f399d8744a
root@controller:~# USER_ID=$(keystone user-list |awk '/\ admin\ / {print $2}')

root@controller:~# keystone user-role-add --user $USER_ID --role $ROLE_ID --tenant_id $TENANT_ID

root@controller:~# ADMIN_TENANT_ID=$(keystone tenant-list |awk '/\ admin\ / {print $2}')
root@controller:~# keystone user-role-add --user $USER_ID --role $ROLE_ID --tenant_id $ADMIN_TENANT_ID

root@controller:~# TENANT_ID=$(keystone tenant-list |awk '/\ cookbook\ / {print $2}')
root@controller:~# PASSWORD=openstack
root@controller:~# keystone user-create --name demo --tenant_id $TENANT_ID --pass $PASSWORD --email demo@localhost --enabled true
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |          demo@localhost          |
| enabled  |               True               |
|    id    | b8271038bf6b4af6ba1644cb07125e7b |
|   name   |               demo               |
| tenantId | 8791c6f5b97f4d268559d18cfc1d1b5c |
+----------+----------------------------------+

root@controller:~# ROLE_ID=$(keystone role-list |awk '/\ Member\ / {print $2}')
root@controller:~# USER_ID=$(keystone user-list |awk '/\ demo\ / {print $2}')
root@controller:~# keystone user-role-add --user $USER_ID --role $ROLE_ID --tenant_id $TENANT_ID

11. Define service endpoint
#Nova API Endpoint
root@controller:~# keystone service-create --name nova --type compute --description 'OpenStack Compute Services'
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |    OpenStack Compute Services    |
|      id     | 3909bed1b2a942a18576801835493ed4 |
|     name    |               nova               |
|     type    |             compute              |
+-------------+----------------------------------+
#EC2 API Endpoint

root@controller:~# keystone service-create --name ec2 --type ec2 --description 'EC2 Services'
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |           EC2 Services           |
|      id     | f0e86154cd71405282d91d089ca6c4cd |
|     name    |               ec2                |
|     type    |               ec2                |
+-------------+----------------------------------+

#Glance Image Service Endpoint

root@controller:~# keystone service-create --name glance --type image --description 'Openstack Image Services'
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |     Openstack Image Services     |
|      id     | ad54a540493b4ee78494e870d5ab1c38 |
|     name    |              glance              |
|     type    |              image               |
+-------------+----------------------------------+
 
#Keystone Identity Service Endpoint
root@controller:~# keystone service-create --name keystone --type identity --description 'Openstack Identity Services'
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |   Openstack Identity Services    |
|      id     | a9dee8a3cb204247913f71a9b60e43a8 |
|     name    |             keystone             |
|     type    |             identity             |
+-------------+----------------------------------+

#Cinder Block Storage Endpoint
root@controller:~# keystone service-create --name volume --type volume --description 'Volume Services'
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |         Volume Services          |
|      id     | 09def68fcf404f9b865efbbafc2232bc |
|     name    |              volume              |
|     type    |              volume              |
+-------------+----------------------------------+
12. Define service
#Nova API
NOVA_SERVICE_ID
root@controller:~# NOVA_SERVICE_ID=$(keystone service-list |awk '/\ nova\ / {print $2}')
root@controller:~# PUBLIC="http://$ENDPOINT:8774/v2/\$(tenant_id)s"
root@controller:~# ADMIN=$PUBLIC
root@controller:~# INTERNAL=$PUBLIC
root@controller:~# keystone endpoint-create --region RegionOne --service_id $NOVA_SERVICE_ID --publicurl $PUBLIC --adminurl $ADMIN --internalurl $INTERNAL
+-------------+-------------------------------------------+
|   Property  |                   Value                   |
+-------------+-------------------------------------------+
|   adminurl  | http://172.16.0.200:8774/v2/$(tenant_id)s |
|      id     |      668046225b054e98b4617ce562cc9487     |
| internalurl | http://172.16.0.200:8774/v2/$(tenant_id)s |
|  publicurl  | http://172.16.0.200:8774/v2/$(tenant_id)s |
|    region   |                 RegionOne                 |
|  service_id |      3909bed1b2a942a18576801835493ed4     |
+-------------+-------------------------------------------+

#EC2  API
root@controller:~# keystone endpoint-create --region RegionOne --service_id $EC2_SERVICE_ID --publicurl $PUBLIC --adminurl $ADMIN --internalurl $INTERNAL
+-------------+-----------------------------------------+
|   Property  |                  Value                  |
+-------------+-----------------------------------------+
|   adminurl  | http://172.16.0.200:8773/services/Admin |
|      id     |     a9990bace400454eacf0e6f0afb5d250    |
| internalurl | http://172.16.0.200:8773/services/Cloud |
|  publicurl  | http://172.16.0.200:8773/services/Cloud |
|    region   |                RegionOne                |
|  service_id |     f0e86154cd71405282d91d089ca6c4cd    |
+-------------+-----------------------------------------+

#Glance Image Service 
root@controller:~# GLANCE_SERVICE_ID=$(keystone service-list |awk '/\ glance\ / {print $2}')

root@controller:~# PUBLIC="http://$ENDPOINT:9292/v1"
root@controller:~# ADMIN=$PUBLIC
root@controller:~# INTERNAL=$PUBLIC
root@controller:~# keystone endpoint-create --region RegionOne --service_id $GLANCE_SERVICE_ID --publicurl $PUBLIC --adminurl $ADMIN --internalurl $INTERNAL
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
|   adminurl  |   http://172.16.0.200:9292/v1    |
|      id     | 5f351c7131f3480a9c649a238b0498b7 |
| internalurl |   http://172.16.0.200:9292/v1    |
|  publicurl  |   http://172.16.0.200:9292/v1    |
|    region   |            RegionOne             |
|  service_id | ad54a540493b4ee78494e870d5ab1c38 |
+-------------+----------------------------------+

#Keystone Identity Service

root@controller:~# KEYSTONE_SERVICE_ID=$(keystone service-list |awk '/\ keystone\ / {print $2}')
root@controller:~# PUBLIC="http://$ENDPOINT:5000/v2.0"
root@controller:~# ADMIN="http://$ENDPOINT:35357/v2.0"                                                                                  root@controller:~# INTERNAL=$PUBLIC
root@controller:~# keystone endpoint-create --region RegionOne --service_id $KEYSTONE_SERVICE_ID --publicurl $PUBLIC --adminurl $ADMIN --internalurl $INTERNAL
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
|   adminurl  |  http://172.16.0.200:35357/v2.0  |
|      id     | 35d5b43205db4f65a86ec4519d08390b |
| internalurl |  http://172.16.0.200:5000/v2.0   |
|  publicurl  |  http://172.16.0.200:5000/v2.0   |
|    region   |            RegionOne             |
|  service_id | a9dee8a3cb204247913f71a9b60e43a8 |
+-------------+----------------------------------+

#Cinder Block Storage
root@controller:~# CINDER_SERVICE_ID=$(keystone service-list |awk '/\ volume\ / {print $2}')                                            root@controller:~# PUBLIC="http://$ENDPOINT:8776/v1/%(tenant_id)s"
root@controller:~# ADMIN=$PUBLIC
root@controller:~# INTERNAL=$PUBLIC
root@controller:~# keystone endpoint-create --region RegionOne --service_id $CINDER_SERVICE_ID --publicurl $PUBLIC --adminurl $ADMIN --internalurl $INTERNAL
+-------------+-------------------------------------------+
|   Property  |                   Value                   |
+-------------+-------------------------------------------+
|   adminurl  | http://172.16.0.200:8776/v1/%(tenant_id)s |
|      id     |      743e40666448482ba96bc85753b00f2c     |
| internalurl | http://172.16.0.200:8776/v1/%(tenant_id)s |
|  publicurl  | http://172.16.0.200:8776/v1/%(tenant_id)s |
|    region   |                 RegionOne                 |
|  service_id |      09def68fcf404f9b865efbbafc2232bc     |
+-------------+-------------------------------------------+

13. Define service's tenant and user
root@controller:~# export ENDPOINT=172.16.0.200
root@controller:~# export SERVICE_TOKEN=ADMIN
root@controller:~# export SERVICE_ENDPOINT=http://${ENDPOINT}:35357/v2.0

root@controller:~# keystone tenant-create --name service --description "Service Tenant" --enabled true
+-------------+----------------------------------+
|   Property  |              Value               |
+-------------+----------------------------------+
| description |          Service Tenant          |
|   enabled   |               True               |
|      id     | 1f0d5094bf15427f9d4cdfb3bf78fa9a |
|     name    |             service              |
+-------------+----------------------------------+
root@controller:~# SERVICE_TENANT_ID=$(keystone tenant-list |awk '/\ service\ / {print $2}')

root@controller:~# keystone user-create --name nova --tenant_id $SERVICE_TENANT_ID --pass nova --email nova@localhost --enabled true    +----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |          nova@localhost          |
| enabled  |               True               |
|    id    | da5efb7af3de45558379e6d5623e5b31 |
|   name   |               nova               |
| tenantId | 1f0d5094bf15427f9d4cdfb3bf78fa9a |
+----------+----------------------------------+
root@controller:~# keystone user-create --name glance --tenant_id $SERVICE_TENANT_ID --pass glance --email glance@localhost --enabled true
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |         glance@localhost         |
| enabled  |               True               |
|    id    | e2f6c14aecb04d5dbda2e8c37cc27d2e |
|   name   |              glance              |
| tenantId | 1f0d5094bf15427f9d4cdfb3bf78fa9a |
+----------+----------------------------------+
root@controller:~# keystone user-create --name keystone --tenant_id $SERVICE_TENANT_ID --pass keystone --email keystone@localhost --enabled true
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |        keystone@localhost        |
| enabled  |               True               |
|    id    | 0ace4043f3324f29b27b79a7882715d7 |
|   name   |             keystone             |
| tenantId | 1f0d5094bf15427f9d4cdfb3bf78fa9a |
+----------+----------------------------------+
root@controller:~# keystone user-create --name cinder --tenant_id $SERVICE_TENANT_ID --pass cinder --email cinder@localhost --enabled true
+----------+----------------------------------+
| Property |              Value               |
+----------+----------------------------------+
|  email   |         cinder@localhost         |
| enabled  |               True               |
|    id    | 8a576492948a4fdfb3f221c10d0a6c67 |
|   name   |              cinder              |
| tenantId | 1f0d5094bf15427f9d4cdfb3bf78fa9a |
+----------+----------------------------------+
root@controller:~# NOVA_USER_ID=$(keystone user-list |awk '/\ nova\ / {print $2}')
root@controller:~# ADMIN_ROLE_ID=$(keystone role-list |awk '/\ admin\ / {print $2}')
root@controller:~# keystone user-role-add --user $NOVA_USER_ID --role $ADMIN_ROLE_ID --tenant_id $SERVICE_TENANT_ID
root@controller:~# GLANCE_USER_ID=$(keystone user-list |awk '/\ glance\ / {print $2}')
root@controller:~# keystone user-role-add --user $GLANCE_USER_ID --role $ADMIN_ROLE_ID --tenant_id $SERVICE_TENANT_ID
root@controller:~# KEYSTONE_USER_ID=$(keystone user-list |awk '/\ keystone\ / {print $2}')
root@controller:~# keystone user-role-add --user $KEYSTONE_USER_ID --role $ADMIN_ROLE_ID --tenant_id $SERVICE_TENANT_ID
root@controller:~# CINDER_USER_ID=$(keystone user-list |awk '/\ cinder\ / {print $2}')
root@controller:~# keystone user-role-add --user $CINDER_USER_ID --role $ADMIN_ROLE_ID --tenant_id $SERVICE_TENANT_ID















