# References

Based off of the [community wiki](https://docs.google.com/document/d/1pzrWJ9h-zANCtyqRgS7Vzla0Y8Ea2-5z2HEi4X75d2Q/edit), vGPU unlock [GitHub](https://github.com/DualCoder/vgpu_unlock), Craft Computing's [video](https://www.youtube.com/watch?v=cPrOoeMxzu0&t=802s) and his [writeups](https://drive.google.com/drive/folders/15hGRYQGB69pES2GyUR9Q2zHVvEAVHxDa). RHEL instructions on [setting up vGPU profiles](https://access.redhat.com/documentation/en-us/red_hat_enterprise_linux/8/html/configuring_and_managing_virtualization/assembly_managing-gpu-devices-in-virtual-machines_configuring-and-managing-virtualization#proc_obtaining-nvidia-vgpu-information-about-your-system_assembly_managing-nvidia-vgpu-devices). Lastly, vGPU unlock discord was a godsend along with _beetlejelly_ for his contribution in _#successful-setups_.  _Resources_ for download [here](https://mega.nz/folder/xhxmFIwS#plgmwukDdylDAKUa_-qygg/folder/9xQyjBYZ).

# Server Specifications Used in Guide
* Ryzen 5 3600
* ZOTAC GeForce® GTX 1080 Ti AMP Edition 11GB (Spoofed as Quadro P6000)
* A-DATA XPG Gammix DDR4 16GB 3200MHz RAM
* TUF B450M-PLUS GAMING
* Host Drivers: NVIDIA-Linux-x86_64-450.124-vgpu-kvm.run
* Guest Drivers: 453.10-quadro-desktop-notebook-win10-64bit-international-whql.exe 

# BIOS Settings

It should already be enabled but for clarity, these should be enabled:
* Intel VT-x/AMD-V, virtualization support
* IOMMU* (Intel VT-D/AMD-Vi/SR-IOV)

*Note: IOMMU is not strictly required. It is only required for Ampere systems and/or something goes wrong without it. Steps to enable it are below.

Edit `/etc/default/grub` and append `amd_iommu=on iommu=pt`:
```
GRUB_CMDLINE_LINUX_DEFAULT="quiet amd_iommu=on iommu=pt"
```
Save the changes
```
update-grub
```
Ensure these modules are loaded by adding them to `/etc/modules`
```
vfio
vfio_iommu_type1
vfio_pci
vfio_virqfd
```
Blacklist Nvidia drivers on host by editing `/etc/modprobe.d/blacklist.conf`
```
blacklist nouveau
```
Save the changes once more and reboot
```
update-initramfs -u -k all
reboot
```
Check dmesg output to see if IOMMU is indeed enabled
```
dmesg | grep -e DMAR -e IOMMU -e AMD-Vi
```

# Unlocking vGPU Functionality on Proxmox 6.4
`uname -r` shows current kernel version of `5.4.140-1-pve`. Using `NVIDIA-Linux-x86_64-460.32.04-vgpu-kvm.run` drivers as well. Replace relevant variables as necessary. (Updated as of 10/11/21)

## Dependencies 
Install required dependencies first (Ensure that kernel headers match current version)
```
apt-get -y install python3-pip dkms git pve-headers-5.4.140-1-pve
```
```
pip3 install frida
```
```
wget http://ftp.br.debian.org/debian/pool/main/m/mdevctl/mdevctl_0.81-1_all.deb
```
```
dpkg -i mdevctl_0.81-1_all.deb
```
## Installation 
First `cd /opt` then clone the repository
```
git clone https://github.com/DualCoder/vgpu_unlock.git 
```
Copy the host driver `*-vgpu-kvm.run` to `/opt/vgpu_unlock`. Download the C Version of vGPU Unlock inside the same folder too.
```
wget https://gist.githubusercontent.com/HiFiPhile/b3267ce1e93f15642ce3943db6e60776/raw/ab7ad3b2700b25150b1b16e9b3c4aa6d46b69099/cvgpu.c
```
Make whole folder executable
```
chmod -R +x vgpu_unlock
```
Build:
```
gcc -fPIC -shared -o cvgpu.o cvgpu.c
```


Copy the vGPU.run file into the `vgpu_unlock` directory and install the NVIDIA GRID vGPU driver, make sure to install it as a dkms module
```
./NVIDIA-Linux-x86_64-450.124-vgpu-kvm.run --dkms
```
Append this line in these two files `/lib/systemd/system/nvidia-vgpud.service` and `/lib/systemd/system/nvidia-vgpu-mgr.service`:
```
# example
[Service]
Type=forking
ExecStart=/usr/bin/nvidia-vgpud
ExecStopPost=/bin/rm -rf /var/run/nvidia-vgpud
Environment="LD_PRELOAD=/opt/vgpu_unlock/cvgpu.o" # <--------- 
```
```
Environment="LD_PRELOAD=/opt/vgpu_unlock/cvgpu.o"
```
Reload system daemons
```
systemctl daemon-reload
```
Modify `/usr/src/nvidia-450.124/nvidia/os-interface.c` and add this after `#include "nv-time.h"`
```
#include "/opt/vgpu_unlock/vgpu_unlock_hooks.c"
```
Modify `/usr/src/nvidia-450.124/nvidia/nvidia.Kbuild` and add this at the bottom of the file
```
ldflags-y += -T /opt/vgpu_unlock/kern.ld
```
Remove the nvidia kernel module using dkms:
```
dkms remove -m nvidia -v 450.124 --all
```
Rebuild and reinstall the nvidia kernel module using dkms:
```
dkms install -m nvidia -v 450.124
```
Finally, reboot
```
reboot
```
## Uninstallation
This may be necessary if the combination of drivers are not good and cause the guest to keep crashing.

Stop all related services:
```
systemctl stop nvidia-vgpud.service nvidia-vgpu-mgr.service
```
Reboot:
```
reboot
```
Remove the Nvidia Kernel Module using dkms:
```
dkms remove -m nvidia -v 450.124 --all
```

## Verifying that it works
Check if there are any errors upon boot with `journalctl -u nvidia-vgpu-mgr`
```
Oct 13 01:10:57 pve systemd[1]: Starting NVIDIA vGPU Manager Daemon...
Oct 13 01:10:57 pve systemd[1]: Started NVIDIA vGPU Manager Daemon.
Oct 13 01:10:57 pve bash[769]: vgpu_unlock loaded.
Oct 13 01:10:57 pve nvidia-vgpu-mgr[769]: vgpu_unlock loaded.
Oct 13 01:10:57 pve nvidia-vgpu-mgr[937]: vgpu_unlock loaded.
Oct 13 01:10:58 pve nvidia-vgpu-mgr[937]: notice: vmiop_env_log: nvidia-vgpu-mgr daemon started
```
View `dmesg | grep NVRM` output for PCI Bus Address
```
# 0000:07:00.0 is the required PCI Bus Address
[6.295544] NVRM: GPU at 0000:07:00.0 has software scheduler DISABLED with policy BEST_EFFORT.
```
Alternatively, run `nvidia-smi`:
```
***
# 00000000:07:00.0 is the required PCI Bus Address but with only 4 leading zeros
# In other words 00000000:07:00.0 ---> 0000:07:00.0
+-----------------------------------------------------------------------------+
| NVIDIA-SMI 460.32.04    Driver Version: 460.32.04    CUDA Version: N/A      |
|-------------------------------+----------------------+----------------------+
| GPU  Name        Persistence-M| Bus-Id        Disp.A | Volatile Uncorr. ECC |
| Fan  Temp  Perf  Pwr:Usage/Cap|         Memory-Usage | GPU-Util  Compute M. |
|                               |                      |               MIG M. |
|===============================+======================+======================|
|   0  GeForce GTX 108...  On   | 00000000:07:00.0 Off |                  N/A |
|  0%   47C    P8    28W / 320W |     28MiB / 11260MiB |      0%      Default |
|                               |                      |                  N/A |
+-------------------------------+----------------------+----------------------+

+-----------------------------------------------------------------------------+
| Processes:                                                                  |
|  GPU   GI   CI        PID   Type   Process name                  GPU Memory |
|        ID   ID                                                   Usage      |
|=============================================================================|
|  No running processes found                                                 |
+-----------------------------------------------------------------------------+
```
***
## Creating the vGPU Profiles
List out available vGPU profiles with `mdevctl types`
```
# P40-Q profiles modified for 1080ti 11GB specifically
# I have added "[Reserved Host]" displaying how much vRAM would be left for the host in case instances are fully saturated
# This may be valuable depending on whether or not the host will be using merged drivers to allow display output
nvidia-46
  Available instances: 11
  [Reserved Host]: 0GB
  Device API: vfio-pci
  Name: GRID P40-1Q
  Description: num_heads=4, frl_config=60, framebuffer=1024M, max_resolution=5120x2880, max_instance=24
nvidia-47
  Available instances: 5
  [Reserved Host]: 1GB
  Device API: vfio-pci
  Name: GRID P40-2Q
  Description: num_heads=4, frl_config=60, framebuffer=2048M, max_resolution=7680x4320, max_instance=12
nvidia-48
  Available instances: 3
  [Reserved Host]: 2GB
  Device API: vfio-pci
  Name: GRID P40-3Q
  Description: num_heads=4, frl_config=60, framebuffer=3072M, max_resolution=7680x4320, max_instance=8
nvidia-49
  Available instances: 2
  [Reserved Host]: 3GB
  Device API: vfio-pci
  Name: GRID P40-4Q
  Description: num_heads=4, frl_config=60, framebuffer=4096M, max_resolution=7680x4320, max_instance=6
nvidia-50
  Available instances: 1
  [Reserved Host]: 5GB
  Device API: vfio-pci
  Name: GRID P40-6Q
  Description: num_heads=4, frl_config=60, framebuffer=6144M, max_resolution=7680x4320, max_instance=4
nvidia-51
  Available instances: 1
  [Reserved Host]: 3GB
  Device API: vfio-pci
  Name: GRID P40-8Q
  Description: num_heads=4, frl_config=60, framebuffer=8192M, max_resolution=7680x4320, max_instance=3
```
We require the PCI Bus Address, an identifier for the vGPU and sets of UUIDs for the VMs. In this configuration, I want to run 2 VMs so I have to choose `nvidia-49`as my vGPU profile. This means I need to generate 2 UUIDs for each of the VMs. UUIDs can be generated on [UUIDGenerator](https://www.uuidgenerator.net/). UUIDv1/UUIDv4 does not really matter as the chances of collision is virtually 0 in such a small application space.
```
# current config
VM1: 1c1f3da7-b3c2-48f5-b948-9635f6797cad
VM2: b24bb001-5f03-4e94-a5c6-63488b8adbb9
PCI Bus Address: 0000:07:00.0
vGPU Profile: nvidia-49
```
Create a mediated device (mdev) of the vGPU profile `nvidia-49` on the "NVIDIA TESLA P40" (1080ti) that runs on the PCI Bus Address `0000:07:00.0`:
```
mdevctl start -u 1c1f3da7-b3c2-48f5-b948-9635f6797cad -p 0000:07:00.0 --type nvidia-49
mdevctl start -u b24bb001-5f03-4e94-a5c6-63488b8adbb9 -p 0000:07:00.0 --type nvidia-49

# to stop a mdev 
mdevctl list
mdevctl stop -u $UUID
```
Make the mediated device persistent:
```
mdevctl define --auto --uuid 1c1f3da7-b3c2-48f5-b948-9635f6797cad
mdevctl define --auto --uuid b24bb001-5f03-4e94-a5c6-63488b8adbb9

# to undefine it by its UUID
mdevctl undefine -u $UUID
# to undefine everything on GPU
mdevctl undefine -p $PCI_Bus_Address
```
The mdev needs to be initialized on startup every time. Run a cronjob that runs this script on startup:
```
# save in /root/startmdev.sh
#!/bin/bash
mdevctl start -u 1c1f3da7-b3c2-48f5-b948-9635f6797cad -p 0000:07:00.0 --type nvidia-49
mdevctl start -u b24bb001-5f03-4e94-a5c6-63488b8adbb9 -p 0000:07:00.0 --type nvidia-49
```
Make it executable:
```
chmod +x startmdev.sh
```
Run `crontab -e` then append the following:

```
@reboot /root/startmdev.sh
```

# VM Configuration
Download the latest [virtio-win.iso](https://fedorapeople.org/groups/virt/virtio-win/direct-downloads/archive-virtio/?C=M;O=D) and upload it to the ISO storage in the Proxmox WebUI. Then, configure the VM as such:
***
![System Settings](https://i.imgur.com/beZyZpG.png?1)
***
![Hard Disk Settings](https://i.imgur.com/DcpmUfG.png?1)
Side note: "Write back" as cache option for best performance is recommended [here](https://pve.proxmox.com/wiki/Windows_10_guest_best_practices)
***
![Network Settings](https://i.imgur.com/eJ4O7od.png)
***
Attach the ISO as a CD/DVD Drive and start the VM. When loading in drivers, navigate to the CDROM and install the following drivers:
* Hard Disk: vioscsi\w10\amd64
* Network: NetKVM\w10\amd64
* Memory Ballooning: Balloon\w10\amd64 
Before installing the Graphics Drivers, it is necessary to enable RDP and install [VBCable](https://download.vb-audio.com/Download_CABLE/VBCABLE_Driver_Pack43.zip). 
## Spoofing the vGPU as a legitimate card 
To avoid the whole shenanigans behind having a license server, we can make the VM think that it has a full Tesla/Quadro card - effectively bypassing the need for licensing. Whether or not it is legal is not something for me to say.

As I have a 1080ti, I will need to spoof it as its equivalent Tesla/Quadro card. Based on [envytool's PCI ID Database](https://envytools.readthedocs.io/en/latest/hw/pciid.html#gp102):

Product (GP102) | Device ID
--- | ---
1080ti | 0x1b06
Tesla P40 | 0x1b38
Quadro P6000 | 0x1b30

>In case there is no Quadro equivalent from envytool's database, find your corresponding chip from [TechPowerUp](https://www.techpowerup.com/gpu-specs/) and cross-reference it in [here](https://download.nvidia.com/XFree86/Linux-x86_64/410.104/README/supportedchips.html). 

```
# current config as mentioned again for convenience
VM1: 1c1f3da7-b3c2-48f5-b948-9635f6797cad
VM2: b24bb001-5f03-4e94-a5c6-63488b8adbb9
```

Navigate to the corresponding VM config file in `/etc/pve/qemu-server/<VM-ID>.conf`
Substitute the relevant values into the line below and insert this in the beginning of `<VM-ID>.conf`:
```
# substitute into this
args: -cpu 'host,-hypervisor,kvm=off' -device 'vfio-pci,sysfsdev=/sys/bus/mdev/devices/[UUID],display=off,id=hostpci0.0,bus=ich9-pcie-port-1,addr=0x0.0,x-pci-device-id=0x[PCI-ID]' -uuid [UUID]

# spoofed into a Quadro P6000 into VM1 (UUID: 1c1f3da7-b3c2-48f5-b948-9635f6797cad)
args: -cpu 'host,-hypervisor,kvm=off' -device 'vfio-pci,sysfsdev=/sys/bus/mdev/devices/1c1f3da7-b3c2-48f5-b948-9635f6797cad,display=off,id=hostpci0.0,bus=ich9-pcie-port-1,addr=0x0.0,x-pci-device-id=0x1b30' -uuid 1c1f3da7-b3c2-48f5-b948-9635f6797cad

# spoofed into a Quadro P6000 into VM2 (UUID: b24bb001-5f03-4e94-a5c6-63488b8adbb9)
args: -cpu 'host,-hypervisor,kvm=off' -device 'vfio-pci,sysfsdev=/sys/bus/mdev/devices/b24bb001-5f03-4e94-a5c6-63488b8adbb9,display=off,id=hostpci0.0,bus=ich9-pcie-port-1,addr=0x0.0,x-pci-device-id=0x1b30' -uuid b24bb001-5f03-4e94-a5c6-63488b8adbb9
```
Simply install the Quadro P6000 drivers [here](), set `Display = none` in Proxmox and you're done!


# Option 2 w/ Licensing

Official Nvidia [Documentation](https://docs.nvidia.com/grid/ls/latest/grid-license-server-user-guide/index.html#installing-nvidia-grid-license-server-linux)
```
sudo groupadd tomcat
```
```
useradd -d /usr/share/tomcat -g tomcat -M -s /bin/false tomcat
```
sudo mkdir -p /usr/share/tomcat
```



***
# Unlocking vGPU Functionality on Proxmox 7.0 (INCOMPLETE)
Quick note, this is an incomplete guide as I never got this to work. Instead I reverted back to working on Proxmox 6.4. This section is kept for the sake of documentation.

`uname -r` shows current kernel version. This is important as this guide is being made on kernel version 5.11 based on [this](https://github.com/rupansh/vgpu_unlock_5.12). This [blogpost](https://wvthoog.nl/proxmox-7-vgpu/#Dependencies) may also prove useful.

Install required dependencies first
```
apt update && apt install pve-headers dkms build-essential make git
```
Clone the relevant repository
```
git clone https://github.com/rupansh/vgpu_unlock_5.12.git
```
Keep in mind when following the steps in the README.md, download these couple of patches and apply it
```
# proxmox 7.0 requires these patches, otherwise don't use this
wget https://raw.githubusercontent.com/wvthoog/nvidia_vgpu_proxmox_7/main/nv-caps.patch
wget https://raw.githubusercontent.com/wvthoog/nvidia_vgpu_proxmox_7/main/nv-frontend.patch
wget https://raw.githubusercontent.com/wvthoog/nvidia_vgpu_proxmox_7/main/nvidia-vgpu-vfio.patch
patch -p0 < ../nv-caps.patch
patch -p0 < ../nv-frontend.patch
patch -p0 < ../nvidia-vgpu-vfio.patch
```
***

# Custom Profiling
Will do a full writeup eventually. It will be all info dump in the meantime.

Refer to [this](https://github.com/mbilker/vgpu_unlock-rs)

VMs won't fail to start if `systemctl restart nvidia-vgpu-mgr.service` is issued as long as the VMs are shutdown first.

`cat /etc/vgpu_unlock/profile_override.toml`
```
# big thanks to Felix on the vGPU discord
# modifiable framebuffer and vram 

[profile.nvidia-55]
features = "GRID-vGaming,8.0"
num_displays = 1
display_width = 1920
display_height = 1080
max_pixels = 2073600
cuda_enabled = 1
frl_enabled = 0
license_type = "NVIDIA vGaming"

[mdev.3155b8a0-02e8-4bdc-b217-805d7d83ffdd]
gpu_type = 57
card_name = "GRID P40-4A"
framebuffer = 0xec000000
pci_id = 0x1b3811f3
```
Refer to this [chat](https://discord.com/channels/829786927829745685/829786927829745688/896277607593693184)

Useful `nvidia-smi` [Queries](https://nvidia.custhelp.com/app/answers/detail/a_id/3751/~/useful-nvidia-smi-queries)

Monitoring framebuffer for vGPU [documentation](https://enterprise-support.nvidia.com/s/article/Monitoring-the-framebuffer-for-NVIDIA-GRID-vGPU-and-GPU-passthrough)

# License Bypass

Refer to [the original license bypass script](https://github.com/KrutavShah/vGPU_LicenseBypass) and [the modified license bypass script](https://github.com/QiuMike/vGPU_LicenseBypass/).

# Interesting Use Cases for vGPUs

A list of tech I will do further writeups on down the line.

* RDSH
* RemoteApp
* VMWare Horizon and [GPO Optimizations](https://www.stephenwagner.com/2021/05/01/vmware-horizon-view-gpo-optimizations/)
* Parsec
* [Looking Glass](https://looking-glass.io/docs/stable/install/#client)


***
# Similar Technologies

Likewise, info dump for now.

EEVBlog thread on Hacking NVCards to Quadro counterpart [#1](https://www.eevblog.com/forum/general-computing/hacking-nvidia-cards-into-their-professional-counterparts/1500/) and [#2](https://www.eevblog.com/forum/general-computing/hacking-nvidia-cards-into-their-professional-counterparts/1475/).

GPU-P [guide](https://www.reddit.com/r/sysadmin/comments/jym8xz/gpu_partitioning_is_finally_possible_in_hyperv/).