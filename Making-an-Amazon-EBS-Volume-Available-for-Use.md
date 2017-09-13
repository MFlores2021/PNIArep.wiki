## To make an EBS volume available for use on Linux

* `sudo file -s /dev/xvdg`
* `sudo mkfs -t ext4 /dev/xvdg`
* `mount /dev/xvdg /data`

## To mount this EBS volume on every system reboot

Add an entry for the device to the /etc/fstab file `sudo nano /etc/fstab` and add
`UUID=4db11a51-0b61-42a3-85dd-345df5da53bd	/data	ext4	defaults,nofail        0       2`

source: http://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ebs-using-volumes.html