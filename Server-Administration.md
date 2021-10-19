# CTs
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

## Setting Up SAMBA Server in a CT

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
Finally, restart the `smbd` service:
```
systemctl restart smbd
```

# VMs

Configuration file is in ` /etc/pve/qemu-server/100.conf`.

## Cloning VMs

For Windows VMs in particular, `sysprep` is required to remove the SID

Linux VMs are much simpler. Update hosts and hostname, and /etc/network/interfaces, reboot. A deploy script could be made with a QnA in bash with user.

## List IOMMU Groups
```
dmesg |egrep group |awk '{print $NF" "$0}' |sort -n
```
# Format New Ext4 Partition

Adapted from this [guide](https://www.tecmint.com/create-new-ext4-file-system-partition-in-linux/)
Find the drive you want to format:
```
lsblk
```
Erase the partition tables with this command and enter `w`:
```
sudo fdisk /dev/sda
```
Properly format it with `mkfs.ext4`:
```
mkfs.ext4 /dev/sda
```

## Mount the New Partition

First create a mount point then mount the newly created ext4 filesystem:
```
mkdir /mnt/sharedDrive
```
```
mount /dev/sda /mnt/sharedDrive
```
To automatically mount the filesystem at boot, put this at the bottom of `/etc/fstab`:
```
# <file system> <mount point> <type> <options> <dump> <pass>
/dev/sda /mnt/sharedDrive ext4 defaults 0 0  
```
For more details, check out the [fstab wiki](https://help.ubuntu.com/community/Fstab).

Alternatively, add an entry to root's crontab:
```
crontab -e
```
```
@reboot mount /dev/sda /mnt/sharedDrive
```

# Mounting SMB Share
Courtesy of [Zadara Storage](https://support.zadarastorage.com/hc/en-us/articles/213024986-How-to-Mount-a-SMB-Share-in-Ubuntu).

Install necessary packages:
```
sudo apt-get install cifs-utils
```
Create a directory in `/mnt` and mount it:
```
sudo mount -t cifs -o user=<user> //<host>/<share> /mnt/<share>
```
## Mounting at Boot

Add the entry to `/etc/fstab`. Refer to [Mounting a New Partition](#mount-the-new-partition) for more details on `fstab`:
```
# snippet from https://linuxize.com/post/how-to-mount-cifs-windows-share-on-linux/
//<host>/<share> /mnt/<share> cifs credentials=/etc/.smbCred 0 0
```
For the sake of security, use a credentials file for authentication. In `/etc/win-credentials`:
```
username: <user>
password: <pass>
```
Apply the correct permissions and mount the share:
```
sudo chown root: /etc/.smbCred
sudo chmod 600 /etc/.smbCred
sudo mount /mnt/<share>
```

# Windows

## Autologin on Boot

Open `regedit` and navigate to:
```
HKEY_LOCAL_MACHINE\SOFTWARE\Microsoft\Windows NT\CurrentVersion\PasswordLess\Device
```
Look for the key `DevicePasswordLessBuildVersion` and change the value to 0. If it is not there, add `DWORD (32-bit) Value` to create your own entry.


# Decreasing Power Usage

Monitor the current CPU frequency to verify if it will downclock later with the tweaks:
```
watch grep \"cpu MHz\" /proc/cpuinfo
```
Alternatively, S-TUI does the same and even shows CPU temperature:
```
apt install -y s-tui
s-tui
```
Install the utility for convenience:
```
sudo apt update && sudo apt install -y linux-cpupower 
```
List available profiles to choose from:
```
cpupower frequency-info
```
Set the preferred governor with the command below. Details on each governor is shown in [ArchWiki](https://wiki.archlinux.org/title/CPU_frequency_scaling#Scaling_governors):
```
cpupower frequency-set -g $governor
```

# CPU Pinning

> In short, CPU pinning is the process of pairing a Virtual CPU to a physical CPU. This is to make sure processes that run on a certain VCPU will be run on the physical CPU that you have determined. This can have its benefits. For example, if you have separate NUMA nodes you can keep your virtual machines on one node to ensure there is no unnecessary latency.

Per [Passthrough Post](https://passthroughpo.st/cpu-pinning-benchmarks/). 

Performance can be had in edge cases such as in gaming workloads. Otherwise, CPU Schedulers these days are quite good these days with little, if at all, performance loss between pinned & unpinned CPUs.

Useful resources on CPU pinning: [Reddit comment](https://www.reddit.com/r/VFIO/comments/7tyaee/cpu_pinning_benchmarks/), [Proxmox specific CPU pinning thread](https://forum.proxmox.com/threads/cpu-pinning.67805/), [Taskset guide](https://linuxhint.com/use-taskset-command/)