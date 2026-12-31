# Runbook: Encrypted HDDs

Both data disks of the homeserver are LUKS2 containers. At boot, Clevis on
the homeserver opens them with the help of Tang on the Raspberry Pi `rasp`,
so nobody has to type anything. Each disk also has its own passphrase, which
works without the Pi.

Use this when a disk stays locked after a boot, or when Tang, a LUKS header
or a disk has to be replaced. Why it is built this way:
[decisions](../decisions.md#hdds-encrypted-unlocked-through-tang).

| | `black_hdd` | `red_hdd` |
| --- | --- | --- |
| Mounted at | `/mnt/black-hdd` | `/mnt/red-hdd` |
| LUKS UUID | `e9b9d88d-b3a1-44fa-9ab7-f67fe9dbfb9c` | `6843f78b-bfe8-4432-a597-6c3fefd4cc45` |
| Filesystem UUID | `17580dad-fb3c-417d-bfb2-38bfc18b5ff6` | `5ab85a44-1ed0-409e-bf52-340ad025e398` |

The passphrases are in the operator's password store and its offline copies.
Copies of both LUKS headers are kept off the homeserver.

## Is everything open?

```bash
systemctl is-active systemd-cryptsetup@black_hdd systemd-cryptsetup@red_hdd nfs-server
findmnt /mnt/black-hdd; findmnt /mnt/red-hdd
```

Three times `active` and two mounts: nothing to do.

## A disk stays locked after a boot

The host still boots and SSH works. What is missing is NFS, and with it
Nextcloud, Paperless, Minecraft and the nightly backups.

1. **Try Tang first.** On the homeserver (Tang answers no other client):

   ```bash
   curl --max-time 5 http://192.168.178.110/adv
   ```

   If it doesn't answer, switch the Pi on or restart it. The homeserver keeps
   asking, so the disks open by themselves shortly after Tang is back.
2. **Without Tang, type the passphrases.** The prompt names the disk it is
   for:

   ```bash
   sudo systemd-tty-ask-password-agent --query
   ```

   If there is no prompt, the unlock is no longer waiting. Start it again,
   and once more for `red_hdd`:

   ```bash
   sudo systemctl start systemd-cryptsetup@black_hdd
   ```
3. **More than 15 minutes after the boot** the mounts have given up. Once the
   disks are open, start what depends on them:

   ```bash
   sudo mount /mnt/black-hdd
   sudo mount /mnt/red-hdd
   sudo systemctl start nfs-server docker
   ```
4. Run the check above, then look at the Pods. One that still reports a stale
   file handle or hangs on its files needs a restart.

Always open a disk through its systemd unit, as above. A disk opened with
`cryptsetup open` or `clevis luks unlock` is not closed at shutdown, and the
next reboot hangs for up to 15 minutes.

## Only one disk is available

NFS needs both disks, because systemd ties `nfs-server` to every exported
path. Unmounting one disk also stops NFS for the other, so every app with
files on it hangs. Plan such work as downtime.

To run with one disk, take the other one's exports out. For a missing
`red-hdd`:

```bash
sudo sed -i '\#^/mnt/red-hdd/#s/^/#/' /etc/exports.d/home-infra.exports
sudo systemctl daemon-reload
sudo systemctl start nfs-server
```

Docker needs both disks as well and stays down. With `red-hdd` missing there
are no backups. The next `site.yml` rollout writes the exports back, so roll
out only when the disk is there again.

## Tang has to be replaced

Tang's keys are not backed up on purpose. After a dead Pi or SD card, or if
the keys may have leaked, the disks get bound to a new key.

1. Set up the Pi with `rasp.yml`
   ([`tang_server`](https://github.com/KandlerLi/home-infra/blob/main/ansible/roles/tang_server/README.md)).
   After a leak, remove the old keys in `/var/lib/tang` first.
2. Read the new key's thumbprint **on the Pi**, not over the network:

   ```bash
   tang-show-keys 80
   ```

   Until now it was `Z8zzo58p4xu-nmbZfoUx17pBvrKsq74_eVQePtWT218`; put the
   new one here.
3. On the homeserver, add the new binding, once per disk. It asks for the
   disk's passphrase and refuses a Tang with another thumbprint:

   ```bash
   disk=/dev/disk/by-uuid/e9b9d88d-b3a1-44fa-9ab7-f67fe9dbfb9c
   thp=Z8zzo58p4xu-nmbZfoUx17pBvrKsq74_eVQePtWT218   # the new thumbprint
   sudo clevis luks bind -d $disk tang "{\"url\":\"http://192.168.178.110\",\"thp\":\"$thp\"}"
   sudo clevis luks list -d $disk
   ```

4. Test the new slot (here 2, from the list) without touching the open disk:

   ```bash
   sudo clevis luks pass -d $disk -s 2 | sudo cryptsetup open --test-passphrase --key-file - $disk && echo works
   ```

5. Only then remove the old slot (here 1). It asks for confirmation and the
   passphrase:

   ```bash
   sudo clevis luks unbind -d $disk -s 1
   ```

6. Save the header again (next section) and destroy the old copy: it still
   opens with the old Tang key.

## Back up and restore a LUKS header

Without its header a disk is unreadable, even with the passphrase. Save it
after every change to a slot, and move the file off the homeserver:

```bash
disk=/dev/disk/by-uuid/e9b9d88d-b3a1-44fa-9ab7-f67fe9dbfb9c
sudo cryptsetup luksHeaderBackup $disk --header-backup-file /root/black-hdd-luks-header.img
```

Restoring overwrites the header. A disk with a damaged header has no
`by-uuid` name, so find it by model and serial number, never by `/dev/sdX`
from memory. The container is the first partition:

```bash
lsblk -o NAME,SIZE,MODEL,SERIAL
ls -l /dev/disk/by-id/ | grep part1
sudo cryptsetup luksHeaderRestore /dev/disk/by-id/<disk>-part1 --header-backup-file <file>
```

Then open the disk as above.

## Replace a disk

Ansible never formats a disk. Using the old UUIDs again means nothing in
`home-infra` has to change, but then the old disk must not be connected at
the same time.

1. Stop what writes to the disk, and copy its contents to a safe place.
   Compare source and copy by checksum
   (`rsync -aHAXnc --numeric-ids --delete -i`): no output means no difference.
2. Partition the new disk and check its serial number once more. Then format
   it with the old LUKS UUID: `cryptsetup luksFormat --type luks2 --uuid …`.
3. Bind it to Tang (steps 3 and 4 above) and save the header.
4. Open it through its unit and create the filesystem with the old UUID:
   `mkfs.ext4 -U … /dev/mapper/black_hdd`.
5. Mount it, copy the data back, compare again, and start NFS and the apps.
6. Reboot once and run the check at the top before deleting the copy.

If the disk held unencrypted data before, overwrite the opened container with
zeros between steps 3 and 4: formatting alone leaves the old data readable.

## What has been tested

- On the homeserver, 2026-12-30 and 2026-12-31: two reboots with Tang
  running. Both disks opened and NFS started without help.
- In a VM with the same Debian release and mount options, 2026-12-31: boot
  without Tang, Tang coming back late, passphrases after the mounts gave up,
  a new Tang key, a restored header, and NFS with one disk.
- **Not tested:** a power cut that hits the homeserver and the Pi together.
