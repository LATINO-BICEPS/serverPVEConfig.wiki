# VMs and CTs Configuration
## CTs
Adapted from [Proxmox Wiki](https://pve.proxmox.com/wiki/Linux_Container#pct_container_images).

To create containers, we need to look for a specific template:
```
pveam update
pveam available --section system
```
Download it to local storage:
```
pveam download ubuntu-21.04-standard_21.04-1_amd64.tar.gz
```
To edit the lxc config directly:
```
vim /etc/pve/lxc/100.conf
```

### Setting Up SAMBA Server
Adapted from this [guide](https://www.techrepublic.com/article/how-to-create-a-samba-share-on-ubuntu-server-20-04/).
 
With the `ubuntu-21.04-standard_21.04-1` template from earlier, give the CT at least 1.5GB of storage. Edit the `.conf` file:
```
# Add to the bottom
unprivileged: 0
mp0: /mnt/sharedDrive,mp=/sharedDrive
```
Start the CT then upgrade all packages:
```
apt update && apt upgrade -y
```
Install the package:
```
apt install samba vim -y
```
Edit the samba share configuration file:
```
vim /etc/samba/smb.conf
```
Append this at the very bottom:
```
[sharedDrive]
   path = /sharedDrive 
   browsable = yes
   writable = yes
   read only = no
   valid users = root  
```
Add a user to Samba. In my case it is root:
```
sudo smbpasswd -a root
```
Afterwards, enable the user with this:
```
sudo smbpasswd -e root
```




