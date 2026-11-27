# VM Hard Disk Setup

## Step 1: Add Hard Disk to the VM

Add a recommended hard disk of **20 GB** to the VM.

## Step 2: Power On the Machine

Power on the VM.

## Step 3: Verify the Disk

Open a terminal and run:

```bash
lsblk
```

The newly added 20 GB disk should appear in the output (e.g., `sdb` with size `20G`).
