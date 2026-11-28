# RAID Lab Manual

## RAID Operations

### 1) RAID 1 (Mirroring)

**Platform:** CentOS

**Prerequisite:** Add 2 hard disks (NVMe recommended), 20 GB each, to the VM.

### Commands

```bash
# Check mdadm help and current RAID status
mdadm -h
cat /proc/mdstat

# List block devices (confirm the two new disks, e.g. nvme0n2 and nvme0n3)
lsblk

# Create the RAID 1 array
sudo mdadm --create /dev/md0 --level=1 --raid-devices=2 /dev/nvme0n2 /dev/nvme0n3

# Verify the array appears
lsblk

# Format the array
sudo mkfs.ext4 /dev/md0

# Create mount point and mount
sudo mkdir /raid-data
sudo mount -t auto /dev/md0 /raid-data/

# Copy test files into the array
cd /raid-data/
sudo cp /etc/fstab .
sudo cp /etc/hosts .
ls

# Check array sync status
cat /proc/mdstat
```

### Expected Output

`cat /proc/mdstat` after creation:

```
Personalities : [raid1]
md0 : active raid1 nvme0n3[1] nvme0n2[0]
      20954112 blocks super 1.2 [2/2] [UU]
```

`[UU]` means both disks are healthy. During initial sync you will see a `resync = xx%` progress line.

### Notes / Corrections

- `cat /proc/mdadm` does not exist. The correct file is **`/proc/mdstat`**.
- `/etc/inittab` does not exist on CentOS 7 and later (systemd replaced it), so `sudo cp /etc/inittab .` fails with "No such file or directory". It is removed above. Use `/etc/hosts` or any other file instead.
- Device names (`nvme0n2`, `nvme0n3`) depend on your VM. Confirm them with `lsblk` before running `mdadm --create`.
