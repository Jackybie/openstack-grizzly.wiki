1. Install openstack compute control node service
vagrant ssh controller
apt-get update
apt-get -y install rabbitmq-server nova-api nova-conductor nova-scheduler nova-objectstore dnsmasq
apt-get install ntp

2. create sanbox compute server by vbox and vagrant
root@jkblife:/home/jackie/cookbook# cat Vagrantfile
# _*_ mode: ruby _*_
# vi: set ft=ruby :

nodes = {
  'controller' => [1, 200],
  'compute' => [1, 201],
  'puppet' => [1, 210],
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
           if prefix == "puppet"
            vbox.customize ["modifyvm", :id, "--memory",2048]
            vbox.customize ["modifyvm", :id, "--cpus",2]
           if prefix == "compute"
            vbox.customize ["modifyvm", :id, "--memory",3172]
            vbox.customize ["modifyvm", :id, "--cpus",2]
            end
           end
         end
       end
    end
 end
end

vagrant up compute
vagrant ssh compute
apt-get -y install nova-compute nova-network nova-api-metadata nova-compute-qemu
apt-get install ntp
service ntp restart

2. config database service on controller
root@controller:~# MYSQL_ROOT_PASS=openstack
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "CREATE DATABASE nova;"
root@controller:~# MYSQL_NOVA_PASS=openstack
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'%' IDENTIFIED BY '${MYSQL_NOVA_PASS}';"
root@controller:~# mysql -uroot -p$MYSQL_ROOT_PASS -e "GRANT ALL PRIVILEGES ON nova.* TO 'nova'@'localhost' IDENTIFIED BY '${MYSQL_NOVA_PASS}';"
vi /etc/nova/nova.conf
sql_connection=mysql://nova:openstack@172.16.0.200/nova

3. config compute service on controller and compute
/etc/nova/nova.conf
[DEFAULT]
dhcpbridge_flagfile=/etc/nova/nova.conf
dhcpbridge=/usr/bin/nova-dhcpbridge
logdir=/var/log/nova
state_path=/var/lib/nova
lock_path=/var/lock/nova
force_dhcp_release=True
iscsi_helper=tgtadm
libvirt_use_virtio_for_bridges=True
connection_type=libvirt
libvirt_type=qemu
root_helper=sudo nova-rootwrap /etc/nova/rootwrap.conf
verbose=True
ec2_private_dns_show_ip=True
api_paste_config=/etc/nova/api-paste.ini
volumes_path=/var/lib/nova/volumes
enabled_apis=ec2,osapi_compute,metadata

sql_connection=mysql://nova:openstack@172.16.0.200/nova
rabbit_host=172.16.0.200

ec2_host=172.16.0.200
ec2_dmz_host=172.16.0.200
ec2_private_dns_show_ip=True

public_interface=eth1
force_dhcp_release=True
auto_assign_floating_ip=True

image_service=nova.image.glance.GlanceImageService
glance_api_servers=172.16.0.200:9292

scheduler_default_filters=AllHostsFilter

iscsi_helper=tgtadm

auth_strategy=keystone




