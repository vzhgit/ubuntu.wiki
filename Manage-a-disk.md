## Extend a file system on an extended volume.
1. umounnt `/dev/whatever`
2. e2fsck /dev/whatever (just to find out whether you are on the safe side)
2. parted (firstly switch to bytes via `unit B` command to extend as much as possible)
3. resize2fs /dev/whatever
4. Remount your partition by `sudo mount -a`

Links:
* https://www.tecmint.com/parted-command-to-create-resize-rescue-linux-disk-partitions/
* https://serverfault.com/questions/509468/how-to-extend-an-ext4-partition-and-filesystem

## Adding a newly created disk
After you added a disk in a portal `sudo fdisk -l` prints a list if available disks and mounts:
For example **sdc** is a newly created disk
```
1. sudo fdisk /dev/sdc
2.  Command (m for help): n # to create a new partition
3. in all other prompts use default values 
4.  Command (m for help): w # to save and exit
```
Formatting Disk Partition with ext4 File System
```
sudo mkfs -t ext4 /dev/sdc1
```

In final output will be UNID of created volume
```
Filesystem UUID: cff68eb8-1334-45fe-bc3a-f92234092603
```
or you can find it in a list of all UUIDs `sudo blkid` or `lsblk -f`

edit fstab file ` sudo nano -Bw /etc/fstab`
```
UUID=cff68eb8-1334-45fe-bc3a-f92234092603       /<mount point>        ext4   defaults        0 2
```
And execute `sudo mount -a` command to automatically mound everything from `/etc/fstab` file