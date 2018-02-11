## Install Debian
### Partitioning
Assuming you have 2 disks configuration: small SSD and large HDD.  
On storage markup step, choose Guided partitioning, and let it use LVM.  
As a result you should have the whole HDD set for root, swap and other stuff, and SDD remained untouched.  
### Selecting additional components
Don't forget to select ssh server on the corresponding page

## Setup SSD cache
### Enable dm_cache <https://bugs.launchpad.net/ubuntu/+source/lvm2/+bug/1423796>
1. sudo echo "dm_cache" >> /etc/initramfs-tools/modules
1. sudo echo "dm_cache_mq" >> /etc/initramfs-tools/modules
1. sudo echo "dm_persistent_data" >> /etc/initramfs-tools/modules
1. sudo echo "dm_bufio" >> /etc/initramfs-tools/modules"
### Tell debian to boot with lvm cache <http://forums.debian.net/viewtopic.php?f=5&t=119644#>
Install the "thin-provisioning-tools" package (which contains the "check_cache" binary). Then, copy the following simple script into "/etc/initramfs-tools/hooks"

    #!/bin/sh
    
    PREREQ="lvm2"
    
    prereqs()
    {
        echo "$PREREQ"
    }
    
    case $1 in
    prereqs)
        prereqs
        exit 0
    ;;
    esac
    
    if [ ! -x /usr/sbin/cache_check ]; then
        exit 0
    fi
    
    . /usr/share/initramfs-tools/hook-functions
    
    copy_exec /usr/sbin/cache_check
    
    manual_add_modules dm_cache dm_cache_mq

Finally, run "update-initramfs -u" to update your initramfs image for the current kernel (or add "-k all" to update for all kernels).
### Setup partitions <http://znoxx.me/2017/01/04/lvm-cache-na-ssd/>
1. "vgextend vg0 /dev/sdb1 - extend main volume group (replace vg0 with your volume group name, if not sure, list all groups with vgs command)
1. lvcreate -L 32M -n cachemeta vg0 /dev/sdb1 - create cache meta partition 1000 times less than SSD size (replace /dev/sdb1 to your ssd device path)
1. lvcreate -l 100%FREE -n cache vg0 /dev/sdb1 - create cache partition
1. lvreduce -l -20M vg0/cache - leave some space for technical purposes
1. lvconvert --type cache-pool --poolmetadata vg0/cachemeta vg0/cache - link metadata with cache
1. lvconvert --type cache --cachepool vg0/cache vg0/root - enabling cache for root partition
### Now, reboot
### Check that SSD cache works <https://h1d3.org/posts/lvm-cache.html>
Use the following command:

    dmsetup -v status vg0/root

Or use the following script, which produce better output formation: <https://github.com/MageSlayer/lvmcache-stats/blob/master/lvmcache-stats>

