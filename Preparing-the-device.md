## Install Debian
### Partitioning
Assuming you have 2 disks configuration: small SSD and large HDD.  
On storage markup step, choose Guided partitioning, and let it use LVM.  
As a result you should have the whole HDD set for root, swap and other stuff, and SDD remained untouched.  
## Setup SSD cache
1. Enabling dm_cache <https://bugs.launchpad.net/ubuntu/+source/lvm2/+bug/1423796>
    1. sudo echo "dm_cache" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_cache_mq" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_persistent_data" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_bufio" >> /etc/initramfs-tools/modules"
1. 