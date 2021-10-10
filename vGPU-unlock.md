# References
Based off of the [community wiki](https://docs.google.com/document/d/1pzrWJ9h-zANCtyqRgS7Vzla0Y8Ea2-5z2HEi4X75d2Q/edit) and vGPU unlock [GitHub](https://github.com/DualCoder/vgpu_unlock).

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
Save the changes once more
```
update-initramfs -u -k all
```
Reboot and check dmesg output if IOMMU is indeed enabled
```
dmesg | grep -e DMAR -e IOMMU -e AMD-Vi
```

# Unlocking vGPU Functionality

As a quick aside, `uname -r` shows current kernel version. This is important as this guide is being made on kernel version 5.11 based on [this](https://github.com/rupansh/vgpu_unlock_5.12).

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
#