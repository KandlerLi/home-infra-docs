# Storage

Which disk holds what, and the rules for touching it. Capacity and backup
status: [`current-state.md`](current-state.md).

## Layout (checked 2026-10-31)

```text
/                      system SSD, ext4, 231 GB
/mnt/black-hdd         ext4, 916 GB, live data      www-data:www-data 2770
├── nextcloud/         Nextcloud data directory (www-data); NFS to k3s, /mnt/ncdata in the Pod
├── paperless-media/   Paperless documents; NFS to k3s
└── blocky/            leftover data of the stopped Docker Blocky
/mnt/red-hdd           ext4, 1.8 TB, backups only   root:root 0755
├── nextcloud-restic/  restic repository of Nextcloud's files (www-data)
├── nextcloud-backup/  Nextcloud pg_dump + config.php CronJob output; NFS to k3s
├── authelia-backup/   Authelia CronJob output; NFS to k3s
├── paperless-export/  Paperless document_exporter output; NFS to k3s
├── stalwart-backup/   Stalwart CronJob tarballs; NFS to k3s
├── vaultwarden-backup/ Vaultwarden CronJob SQLite snapshots; NFS to k3s
├── minecraft-backup/  Minecraft world tarballs from the Pod's backup sidecar; NFS to k3s
└── laptop-restic/     chroot of the SFTP-only laptop-backup account; restic repository in repo/
/var/lib/libvirt/k3s   qcow2 disks of k3s-node-1 and k3s-node-3 (system SSD)
```

The tree shows managed paths only. Live data on `black-hdd`, backups on
`red-hdd`: keep it that way when placing anything new.

Both HDDs are ext4 inside a LUKS2 container, opened at boot through Tang:
[Encrypted HDDs](runbooks/encrypted-hdds.md).

## Rules

- NFS needs both HDDs. Unmounting one stops NFS for all apps, so treat it as
  downtime ([runbook](runbooks/encrypted-hdds.md#only-one-disk-is-available)).
- The `storage` role mounts both disks by UUID and sets only the mount
  point's own owner and mode. Automation never changes ownership or
  permissions recursively below either mount.
- Do not reorganise `/mnt/black-hdd` or move the Nextcloud data directory
  during unrelated work: Nextcloud's root storage id contains the path
  `/mnt/ncdata` it is mounted at. A full Nextcloud restore needs the data
  directory (restic) and the database dump plus `config.php`
  (`nextcloud-backup`, also inside restic).
- Never delete an unidentified directory or Docker volume as routine
  cleanup; prove what owns it first.
- NFS exports go to one client IP each, with `root_squash` (the
  `nfs_server` role asserts this). A k3s workload writing to an export
  runs as the uid/gid that owns the directory on the host (e.g.
  Paperless 983/978).
- k3s hostPath PV directories on node-1 whose workload runs as non-root
  are created by `home-infra`'s `k3s_node_host_path_dirs` with that
  workload's uid/gid (both Postgres 70, Nextcloud 33), since a
  Pod under PodSecurity `restricted` can't chown its own volume.
- `downloads/` is visible in Nextcloud as an external storage, but it is
  not part of Nextcloud's restic backup and has no backup of its own
  (deliberately: large, re-downloadable).
- The k3s VM disks on the system SSD are not backed up; anything stateful
  in k3s that matters gets a backup to `red-hdd` (see `current-state.md`).
