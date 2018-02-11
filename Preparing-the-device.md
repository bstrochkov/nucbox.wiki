## Install Debian
### Partitioning
Assuming you have 2 disks configuration: small SSD and large HDD.  
On storage markup step, choose Guided partitioning, and let it use LVM.  
As a result you should have the whole HDD set for root, swap and other stuff, and SDD remained untouched.  
## Setup SSD cache
1. Enable dm_cache <https://bugs.launchpad.net/ubuntu/+source/lvm2/+bug/1423796>
    1. sudo echo "dm_cache" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_cache_mq" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_persistent_data" >> /etc/initramfs-tools/modules
    1. sudo echo "dm_bufio" >> /etc/initramfs-tools/modules"
1. Install the "thin-provisioning-tools" package (which contains the "check_cache" binary). Then, copy the following simple script into "/etc/initramfs-tools/hooks":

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

"Finally, run "update-initramfs -u" to update your initramfs image for the current kernel (or add "-k all" to update for all kernels). "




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

