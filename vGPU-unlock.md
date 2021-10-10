# References
Based off of the [community wiki](https://docs.google.com/document/d/1pzrWJ9h-zANCtyqRgS7Vzla0Y8Ea2-5z2HEi4X75d2Q/edit) and vGPU unlock [GitHub](https://github.com/DualCoder/vgpu_unlock).

# BIOS Settings
It should already be enabled but for clarity, these should be enabled:
* Intel VT-x/AMD-V, virtualization support
* IOMMU* (Intel VT-D/AMD-Vi/SR-IOV)

*Note: IOMMU is not strictly required. It is only required for Ampere systems and/or something goes wrong without it.
As an aside, `uname -r` shows current kernel version.
