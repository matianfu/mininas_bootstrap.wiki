# Pool Folders

```
/mnt/1
/mnt/2
/mnt/3
/mnt/4
```

(in __post_install)

ownership : `admin:admin`

permission: 0755

# Script File

```
/usr/local/sbin/mininas*         # deployed in __post_install
```

# DVM Data Overlay

Path: `/etc/mininas/data/dvm`

```
├── disks
├── pools
│   ├── 1
│   │   ├── name           <-- 'winsun-1', quote not included
│   │   ├── snapshot
│   │   └── unitname       <-- 'mnt-1', actually not required now
│   ├── 2
│   │   ├── name
│   │   ├── snapshot
│   │   └── unitname
│   ├── 3
│   │   ├── name
│   │   ├── snapshot
│   │   └── unitname
│   ├── 4
│   │   ├── name
│   │   ├── snapshot
│   │   └── unitname
│   └── mountpoint
└── volumes
```

`disks` is used for storing disk information (by `mininas_disk_probe`)

`pools/#/snapshot` is used for storing snapshot (by mininas_pool_snapshot`)

# Unit File

## /mnt/1 mount

`/lib/systemd/system/mnt-1.mount`

initial state:

```
[Unit]
Description='/mnt/1' Mountpoint
# OnFailure=mnt-1-mount-failure.service

[Mount]
What=
Where=/mnt/1
Type=btrfs

[Install]
WantedBy=multi-user.target
```
initially **disabled** after installation. (__post_install, basic files)

## initial_pool_refresh

```
[Unit]
Description=Initial DVM Pool Refresh

After=mnt-1.mount
Before=mininas.service

[Service]
Type=oneshot
ExecStart=/usr/local/sbin/mininas_pool_refresh

[Install]
WantedBy=multi-user.target
```


