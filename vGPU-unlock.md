***
# References
Based off of the [community wiki](https://docs.google.com/document/d/1pzrWJ9h-zANCtyqRgS7Vzla0Y8Ea2-5z2HEi4X75d2Q/edit) and vGPU unlock [GitHub](https://github.com/DualCoder/vgpu_unlock). Resources for download [here](https://mega.nz/folder/xhxmFIwS#plgmwukDdylDAKUa_-qygg/folder/9xQyjBYZ).
***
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

***
# Unlocking vGPU Functionality on Proxmox 6.4
`uname -r` shows current kernel version of `5.4.140-1-pve`. Using `NVIDIA-Linux-x86_64-460.32.04-vgpu-kvm.run` drivers as well. Replace relevant variables as necessary. (Updated as of 10/11/21)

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
First `cd /opt` then clone the repository
```
git clone https://github.com/DualCoder/vgpu_unlock.git 
```
Make whole folder executable
```
chmod -R +x vgpu_unlock
```
Copy the vGPU.run file into the `vgpu_unlock` directory and install the NVIDIA GRID vGPU driver, make sure to install it as a dkms module
```
./NVIDIA-Linux-x86_64-460.32.04-vgpu-kvm.run --dkms
```
Modify `/lib/systemd/system/nvidia-vgpud.service` and `/lib/systemd/system/nvidia-vgpu-mgr.service` to use `vgpu_unlock` as the executable
```
# example
ExecStart=/opt/vgpu_unlock/vgpu_unlock /usr/bin/nvidia-vgpud
```
```
/opt/vgpu_unlock/vgpu_unlock
```
Reload system daemons
```
systemctl daemon-reload
```
Modify `/usr/src/nvidia-460.32.04/nvidia/os-interface.c` and add this after `#include "nv-time.h"`
```
#include "/opt/vgpu_unlock/vgpu_unlock_hooks.c"
```
Modify `/usr/src/nvidia-460.32.04/nvidia/nvidia.Kbuild` and add this at the bottom of the file
```
ldflags-y += -T /opt/vgpu_unlock/kern.ld
```
Remove the nvidia kernel module using dkms:
```
dkms remove -m nvidia -v 460.32.04 --all
```
Rebuild and reinstall the nvidia kernel module using dkms:
```
dkms install -m nvidia -v 460.32.04
```
Finally, reboot
```
reboot
```
## Verify it works
Check if there are any errors upon boot
```
journalctl -u nvidia-vgpu-mgr
```
View `dmesg` output for PCI bus address
```
# 0000:07:00.0 is what we are looking for
[6.295544] NVRM: GPU at 0000:07:00.0 has software scheduler DISABLED with policy BEST_EFFORT.
```
Alternatively, run `./nvidia-smi`
```
# 00000000:07:00.0 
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
Refer to [this](https://github.com/mbilker/vgpu_unlock-rs)
# License Bypass
Refer to [this](https://github.com/KrutavShah/vGPU_LicenseBypass).