# Aws-Extend-or-increase-the-EC2-Root-EBS-Volume

## Architecture / Process Diagram

![AWS EC2 Root EBS Volume Expansion](./images/ec2-ebs-expansion.png)



# Extend the EC2 Root EBS Volume (No Reboot)

Volume: `vol-0a488a62ce66d4e62` (us-east-1), resized from 30 GiB to 50 GiB.
Root device: `/dev/nvme0n1`, partition 1, ext4.

Device names and filesystem type can differ on other servers, so check them first.

## 1. Check current usage

```bash
df -hT /
lsblk
sudo du -xh --max-depth=1 / 2>/dev/null | sort -rh
sudo du -xh --max-depth=1 /var 2>/dev/null | sort -rh
```

## 2. Save the PM2 process list

```bash
pm2 status
pm2 save
pm2 startup   # run the command it prints
```

## 3. Take a snapshot (backup)

AWS console: EC2 > Volumes > select the volume > Actions > **Create snapshot**.

## 4. Modify the volume

AWS console: EC2 > Volumes > select the volume > Actions > **Modify volume** > set Size to 50 > **Modify**.

Continue once the state shows `optimizing` or `completed`. A volume cannot be shrunk later.

## 5. Extend the partition and filesystem

```bash
lsblk                              # disk should show 50G
sudo growpart /dev/nvme0n1 1       # note the space before 1
sudo resize2fs /dev/nvme0n1p1      # ext4
```

For an xfs filesystem, use `sudo xfs_growfs -d /` instead of `resize2fs`.

## 6. Verify

```bash
df -hT /
lsblk
pm2 status
```

Check that the application opens normally.

## Result

| | Before | After |
|---|---|---|
| Root partition | 28.9G | 48.9G |
| Filesystem size | 28G | 48G |
| Used | 20G | 20G |
| Available | 8.4G | 28G |
| Usage | 71% | 42% |
