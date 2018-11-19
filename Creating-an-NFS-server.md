```
sudo lvcreate -L 1G -n srv_nfsroot vg00 /dev/sdb2
sudo mkfs.xfs /dev/vg00/srv_nfsroot
echo "$(sudo blkid /dev/vg00/srv_nfsroot | cut -d' '  -f2)  /srv/nfsroot  xfs  defaults,noatime  0 0" | sudo tee -a /etc/fstab
sudo mount /srv/nfsroot

sudo zypper install yast2-nfs-server
sudo yast2 nfs_server add mountpoint=/srv/nfsroot hosts='*' options='rw,sync,no_subtree_check'
sudo yast2 nfs_server start
```

results in:
```
sauer@lightning:~/kubic.local/automation$ cat /etc/exports
/srv/nfsroot    *(rw,sync,no_subtree_check)
sauer@lightning:~/kubic.local/automation$ sudo mount lightning:/srv/nfsroot /mnt/tmp/ -t nfs
sauer@lightning:~/kubic.local/automation$ sudo touch /srv/nfsroot/somefile
sauer@lightning:~/kubic.local/automation$ ls /mnt/tmp
somefile
sauer@lightning:~/kubic.local/automation$ grep /mnt/tmp /proc/mounts
lightning:/srv/nfsroot /mnt/tmp nfs4 rw,relatime,vers=4.2,rsize=1048576,wsize=1048576,namlen=255,hard,proto=tcp,timeo=600,retrans=2,sec=sys,clientaddr=192.168.0.132,local_lock=none,addr=192.168.0.132 0 0
```

Note that exporting a directory read-write to the world is typically an absurdly bad idea.