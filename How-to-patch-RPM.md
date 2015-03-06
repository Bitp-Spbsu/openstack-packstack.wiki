1. Edit file ~/.rpmmacros:  
`# Path to top of build area`  
`%_topdir    /home/you/src/rpm`  

2. Create directory hierarchy:  
`$ mkdir -p ~/src/rpm`  
`$ cd ~/src/rpm`  
`$ mkdir BUILD RPMS SOURCES SPECS SRPMS`  
`$ mkdir RPMS/{i386,i486,i586,i686,noarch}`  

3. Download source RPM to be changed, e.g:  
`$ wget https://repos.fedorapeople.org/repos/openstack/openstack-icehouse/epel-6/openstack-packstack-2014.1.1-0.30.dev1258.el6.src.rpm` 

4. Install the SRPM:   
`$ rpm -ivh openstack-packstack-2014.1.1-0.30.dev1258.el6.src.rpm`

5. Unpack source code files and create directory for new code:    
`$ cd BUILD`  
`$ tar zxvf ../SOURCES/packstack-2014.1.1dev1258.tar.gz`  
`$ cp -r packstack-2014.1.1dev1258/ packstack-2014.1.1dev1258p`

6. Modify files needed files.

7. Create patch file:  
`$ diff -uNr packstack-2014.1.1dev1258 packstack-2014.1.1dev1258p > ../SOURCES/ceph-backend.patch`

8. Add the patch to the package:  
`$ cd ..`  
`$ vim -ba SPECS/openstack-packstack.spec`  
`Patch0: ceph-backend.patch`  
`%prep`  
`%setup ...`  
`%patch0 -p1`  

9. Rebuild the package:  
`$ rpmbuild -ba SPECS/openstack-packstack.spec`

Helpful link: http://bradthemad.org/tech/notes/patching_rpms.php