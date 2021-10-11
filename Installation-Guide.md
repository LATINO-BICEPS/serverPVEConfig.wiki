# Creating a bootable USB Drive using RUFUS
1) Use MBR Partition
2) Tick List USB Hard Drives
3) Use DD mode instead of ISO mode

# BIOS Options
* Enable Virtualization (SVM for Ryzen)
* Enable IOMMU/VT-d for PCIE Passthrough

# Proxmox VE Installer 
## swapsize
Defines the size of the swap volume. Recommended to set to a quarter of total RAM (4GB swap for 16GB RAM).

## maxroot 
Defines the maximum size of the root volume, which stores the operation system and also ISOs.

## maxvz
Defines the maximum size of the data volume. It is used to store guest images (VM data) which is mounted in /var/lib/vz.

## minfree
Defines the amount of free space left in the LVM volume group pve. This is required for LVM Snapshots.

## Current Config on WD Blue SN500 NVMe SSD
* hdsize: 465GB
* swapsize: 4GB
* maxvz: 400GB
* maxroot: 50GB
* Hostname: pve.home.lan
Refer to [this](https://linoxide.com/how-extend-resize-lvm-partition-linux/) to resize the volumes down the line.