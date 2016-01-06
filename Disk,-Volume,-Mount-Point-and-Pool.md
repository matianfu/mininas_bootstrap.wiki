# Persistent Data

```
/etc/mininas/data/dvm$ tree
.
├── disks                  <-- disk info stored here, never removed
├── pools
│   └── 1
│       ├── name           <-- contains user-defined pool name, such as winsun
│       ├── snapshot       <-- latest snapshot of a working volume
│       └── unitname       <-- systemd unit file name, such as mnt-1, which means /mnt/1
└── volumes
```
# Device Data

