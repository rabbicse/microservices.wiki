## Disable swap off
swapoff of linux system by the following command:
```
sudo swapoff -a
```

Run the following command to open fstab file under /etc directory

```
sudo vim /etc/fstab
```

It should look the following snippet.
```
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/ubuntu-vg/ubuntu-lv during curtin installation
/dev/disk/by-id/dm-uuid-LVM-bQpQVGAVGOn3j9xMxnZtcLpXEXrvKqaLo1oB32yyvQaUf4ch14r3Z0QtG4j0Tg1E / ext4 defaults 0 1
# /boot was on /dev/sda2 during curtin installation
/dev/disk/by-uuid/cdaba124-8b1f-4579-9d2f-bd82f921cf66 /boot ext4 defaults 0 1
/swap.img       none    swap    sw      0       0
```

Commented out the following line by:
```
#/swap.img       none    swap    sw      0       0
```

So the final output should lokk like the following snippet.
```
# /etc/fstab: static file system information.
#
# Use 'blkid' to print the universally unique identifier for a
# device; this may be used with UUID= as a more robust way to name devices
# that works even if disks are added and removed. See fstab(5).
#
# <file system> <mount point>   <type>  <options>       <dump>  <pass>
# / was on /dev/ubuntu-vg/ubuntu-lv during curtin installation
/dev/disk/by-id/dm-uuid-LVM-yiV1ENGt384BlUdDC6Ie02TJ1qT3E9wmNe2WShFPo5RPeoEtPyZdqMUUqH0PRQ1Q / ext4 defaults 0 1
# /boot was on /dev/sda2 during curtin installation
/dev/disk/by-uuid/a5b2d4a1-daee-43b4-96c1-9ac203582eea /boot ext4 defaults 0 1
#/swap.img      none    swap    sw      0       0
~             
~       
"/etc/fstab" 12L, 658B                                                                                                                                                                           12,1          All

```

Write the following command:
```
free -h
```

It should show the snippet like below:
```
master@master:~$ free -h
               total        used        free      shared  buff/cache   available
Mem:           3.8Gi       345Mi       2.9Gi       1.0Mi       537Mi       3.2Gi
Swap:             0B          0B          0B
```

Write the following commands to confirm:
```
sudo mount -a
free -h
```