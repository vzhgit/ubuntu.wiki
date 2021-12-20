After you added a disk in a portal `sudo fdisk -l` prints a list if available disks and mounts:
For example **sdc** is a newly created disk
```
1. sudo fdisk /dev/sdc
2.  Command (m for help): n # to create a new partition
3. in all other prompts use default values 
4.  Command (m for help): w # to save and exit
```
In final output will be UNID of created volume
```
Filesystem UUID: cff68eb8-1334-45fe-bc3a-f92234092603
```
or you can find it in a list of all UUIDs `sudo blkid`

edit fstab file ` sudo nano -Bw /etc/fstab`
```
UUID=cff68eb8-1334-45fe-bc3a-f92234092603       /<mount point>        ext4   defaults        0 2
```
And execute `sudo mount -a` command to automatically mound everything from `/etc/fstab` file