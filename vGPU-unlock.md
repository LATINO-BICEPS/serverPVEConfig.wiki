***
# References
Based off of the [community wiki](https://docs.google.com/document/d/1pzrWJ9h-zANCtyqRgS7Vzla0Y8Ea2-5z2HEi4X75d2Q/edit) and vGPU unlock [GitHub](https://github.com/DualCoder/vgpu_unlock).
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
`uname -r` shows current kernel version of `5.4.140-1-pve`. (Updated as of 10/11/21)

Install required dependencies first (Ensure that kernel headers match current version)
```
apt-get -y install python3-pip dkms git pve-headers-5.4.140-1-pve
```
```
pip3 install frida
```
First `cd /opt` then clone the repository
```
git clone https://github.com/DualCoder/vgpu_unlock.git 
```
Make whole folder executable
```
chmod -R +x vgpu_unlock
```
Follow the installation instructions outlined in the [README.md](https://github.com/DualCoder/vgpu_unlock#readme)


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
# License Bypass
Refer to [this](https://github.com/KrutavShah/vGPU_LicenseBypass).