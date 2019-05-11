> This page is a community contribution. Not official dietPi Documentation

## Creating DietPi
Prior to be shipped, the script PREP_SYSTEM_FOR_DIETPI.sh is executed on every imagefile. 

## Frist boot
On the first boot of a fresh install of DietPi. The systemd services are launched in the following order :

0. DietPi-FS_partition_resize

_**TODO missing information**_

Then when you login `rootfs/etc/bashrc.d/dietpi.bash` is executed



## Second boot
_**TODO**_

## On normal operation

The following services are launched in this order 

1. DietPi-RAMlog
2. DietPi-RAMdisk 
3. DietPi-PreBoot 
4. DietPi-Boot
5. DietPi-PostBoot

Then when you login `rootfs/etc/bashrc.d/dietpi.bash` is launched

