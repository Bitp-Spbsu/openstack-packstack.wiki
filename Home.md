# Welcome to the openstack-packstack wiki!

* New options in answer file:  
`CONFIG_CINDER_BACKEND=ceph`  
`CONFIG_CEPH_STORAGE_HOSTS=<IP_of_ceph_storage_node(s)>`
`CONFIG_CEPH_PUBNETWORK=<IP_of_public_network>`  
`CONFIG_CEPH_CLUSTERNETWORK=<IP_of_cluster_network>`  
`CONFIG_CEPH_MOUNT_POINT=<path>`  

* Modified scripts:  
/packstack/plugins/prescript_000.py  
/packstack/plugins/cinder_250.py  
/packstack/plugins/nova_300.py  
/packstack/plugins/neutron_350.py  
/packstack/puppet/templates/cinder_ceph.pp  
/packstack/puppet/templates/nova_ceph.pp  
/packstack/puppet/templates/neutron_ml2_options.pp  

[How to patch RPM](https://github.com/Bitp-Spbsu/openstack-packstack/wiki/How-to-patch-RPM)