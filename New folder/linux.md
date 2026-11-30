# Linux Administration & Troubleshooting Notes

Crisp reference for Linux boot flow, commands, storage, permissions, and troubleshooting.

---

## 1. Linux Boot Process

1. **BIOS / UEFI**: Hardware POST and locates boot device.
2. **Bootloader (GRUB)**: Loads the Linux kernel and `initramfs`.
3. **Kernel & `initramfs`**: Mounts temporary root filesystem and loads drivers.
4. **Init System (`systemd` / SysVinit)**: PID 1 starts system services, mounts `/` and `/etc/fstab` targets, and reaches the default target.

---

## 2. Files, Links & Permissions

- **Zero-size file**: `touch file.txt` or `> file.txt`
- **Soft (symbolic) link**: Points to a path; works across filesystems and directories.
  ```bash
  ln -s /path/to/source /path/to/symlink
  ```
- **Hard link**: Points directly to the same inode; same filesystem only, files only.
  ```bash
  ln /path/to/source /path/to/hardlink
  ```
- **Inode**: Metadata structure storing file permissions, owner, timestamps, and disk block pointers (not filename). Check with `ls -li` or `df -i`.
- **List directories only**: `ls -d */` or `find . -maxdepth 1 -type d`
- **Permissions & `umask`**:
  ```bash
  chmod 750 script.sh       # rwxr-x---
  chown user:group file.txt
  umask                     # default mask (e.g., 0022 -> files 644, dirs 755)
  ```
- **Read-only `vi`**: `vi -R filename` or `view filename`

---

## 3. Processes, Services & Logs

```bash
# Services & boot startup
systemctl status nginx
systemctl enable --now nginx
journalctl -u nginx -f            # follow systemd service logs

# Processes & priorities
ps aux | grep java
top                               # or htop (interactive UI)
mpstat -P ALL 1                   # per-CPU utilization
nice -n 10 ./job.sh               # start with lower priority (-20 highest, 19 lowest)
renice -n 5 -p <PID>              # adjust running process priority
kill <PID>                        # SIGTERM (graceful)
kill -9 <PID>                     # SIGKILL (force)

# Java thread dump
jstack <PID> > threaddump.txt     # or: kill -3 <PID>

# Live logs & background jobs
tail -f /var/log/syslog
nohup ./script.sh > app.log 2>&1 &
```

---

## 4. Networking & Firewall

```bash
ping -c 4 host                    # ICMP reachability
ss -tulnp                         # listening TCP/UDP ports + PIDs (replaces netstat)
lsof -i :8080                     # process using port 8080
curl -I https://example.com       # HTTP headers check
wget https://example.com/file.tar.gz
telnet host 443                   # or: nc -zv host 443

# Firewalld (RHEL/CentOS/Rocky)
sudo firewall-cmd --permanent --add-port=8080/tcp
sudo firewall-cmd --reload

# UFW (Ubuntu/Debian)
sudo ufw allow 8080/tcp
```

---

## 5. Shell, Cron & SSH

- **Shebang**: `#!/bin/bash` at line 1 specifies the script interpreter.
- **Special variables**: `$?` (last exit code), `$#` (arg count), `$*` (all args as one string), `$@` (all args separately).
- **Environment variables**: `export APP_ENV=prod` shares variables with child processes.
- **Text tools**: `grep`/`egrep` (`grep -E`) search patterns; `sed` transforms streams; `awk` processes columns.
- **Passwordless SSH**:
  ```bash
  ssh-keygen -t ed25519
  ssh-copy-id user@remote-host
  ```
- **Crontab** (`crontab -e` to edit, `crontab -l` to list):
  ```cron
  # min hour day month weekday command
  0 2 * * * /usr/local/bin/backup.sh >> /var/log/backup.log 2>&1
  ```

---

## 6. Storage Mounting & Disk Usage

```bash
df -h                             # filesystem usage
du -sh /var/log/*                 # directory sizes
free -h                           # memory & swap usage
```

### Partition, Format, Mount & Persist

```bash
lsblk                             # 1. Identify disk (e.g., /dev/sdb)
sudo fdisk /dev/sdb               # 2. Create partition (/dev/sdb1)
sudo mkfs.ext4 /dev/sdb1          # 3. Format partition
sudo mkdir -p /mnt/mydata         # 4. Create mount point
sudo mount /dev/sdb1 /mnt/mydata  # 5. Mount
df -h                             # 6. Verify
```

Make permanent in `/etc/fstab` (prefer `UUID` from `blkid`):

```text
UUID=<uuid-from-blkid>  /mnt/mydata  ext4  defaults,nofail  0  2
```

Test before rebooting: `sudo mount -a`.

---

## 7. Granting `sudo` Access

Always edit `/etc/sudoers` via `visudo` (syntax-checked) or drop a file in `/etc/sudoers.d/`:

```bash
sudo visudo -f /etc/sudoers.d/newuser
```

```text
newuser ALL=(ALL:ALL) ALL
```
