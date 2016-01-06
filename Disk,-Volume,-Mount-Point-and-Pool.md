# The Model
(TBD)

# Directory Structure

## Persistent Data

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
## Chassis Data

Chassis data defines mapping from chassis slot number to system bus connectivity.

```
/etc/mininas/chassis$ tree
.
└── static
    ├── ata
    │   ├── 1              <-- something like "/devices/pci0000:00/0000:00:0e.0/ata1"
    │   └── 2
    └── usb
        ├── 1
        └── 2
```

## Run-time Data

### Tree View

First, created a volume with both sda and sdb, then forcefully created a new volume with only sda.

```
root@winsuntech:/run/mininas/dvm# tree
.
├── chassis
│   ├── 1
│   │   ├── disk -> /etc/mininas/data/dvm/disks/WDC_WD5000AAKX-08U6AA0_WD-WCC2E2LH8JRX
│   │   ├── fs
│   │   │   ├── btrfs_devid
│   │   │   ├── btrfs_dev_size
│   │   │   ├── btrfs_dev_used
│   │   │   ├── id_btrfs_ready
│   │   │   ├── id_fs_type
│   │   │   ├── id_fs_usage
│   │   │   ├── id_fs_uuid
│   │   │   └── id_fs_uuid_sub
│   │   ├── mounted
│   │   └── path
│   └── 2
│       ├── disk -> /etc/mininas/data/dvm/disks/WDC_WD5000AAKX-60U6AA0_WD-WCC2E4JRRYN1
│       ├── fs
│       │   ├── btrfs_devid
│       │   ├── btrfs_dev_size
│       │   ├── btrfs_dev_used
│       │   ├── id_btrfs_ready
│       │   ├── id_fs_type
│       │   ├── id_fs_usage
│       │   ├── id_fs_uuid
│       │   └── id_fs_uuid_sub
│       ├── mounted
│       └── path
├── pools
│   └── 1
│       ├── autostart
│       ├── enabled
│       ├── mounted
│       ├── mountpoint
│       ├── root -> /mnt/winsun
│       ├── type
│       ├── uuid
│       └── volume -> /run/mininas/dvm/volumes/e33dc9e4-a24c-4f38-a5b7-aaa6f8abf952
└── volumes
    ├── 63c3ee3d-f6e1-4049-b3b2-ba9bfba00077
    │   ├── missing
    │   │   └── 1
    │   ├── ready
    │   │   └── 2 -> /run/mininas/dvm/chassis/2
    │   ├── ready-by-devid
    │   │   └── 2
    │   ├── state
    │   ├── total
    │   └── uuid
    └── e33dc9e4-a24c-4f38-a5b7-aaa6f8abf952
        ├── missing
        ├── ready
        │   └── 1 -> /run/mininas/dvm/chassis/1
        ├── ready-by-devid
        │   └── 1
        ├── state
        ├── total
        ├── usage
        │   ├── data
        │   ├── metadata
        │   └── systemdata
        └── uuid

23 directories, 38 files
```

### Expanded (All Symlinks Followed)

```
root@winsuntech:/mnt/snapshot# tree
.
├── chassis
│   ├── 1
│   │   ├── disk
│   │   │   ├── id_ata_rotation_rate_rpm
│   │   │   ├── id_ata_sata
│   │   │   ├── id_ata_sata_signal_rate_gen1
│   │   │   ├── id_ata_sata_signal_rate_gen2
│   │   │   ├── id_model
│   │   │   ├── id_revision
│   │   │   ├── id_serial_short
│   │   │   └── id_wwn
│   │   ├── fs
│   │   │   ├── btrfs_devid
│   │   │   ├── btrfs_dev_size
│   │   │   ├── btrfs_dev_used
│   │   │   ├── id_btrfs_ready
│   │   │   ├── id_fs_type
│   │   │   ├── id_fs_usage
│   │   │   ├── id_fs_uuid
│   │   │   └── id_fs_uuid_sub
│   │   ├── mounted
│   │   └── path
│   └── 2
│       ├── disk
│       │   ├── id_ata_rotation_rate_rpm
│       │   ├── id_ata_sata
│       │   ├── id_ata_sata_signal_rate_gen1
│       │   ├── id_ata_sata_signal_rate_gen2
│       │   ├── id_model
│       │   ├── id_revision
│       │   ├── id_serial_short
│       │   └── id_wwn
│       ├── fs
│       │   ├── btrfs_devid
│       │   ├── btrfs_dev_size
│       │   ├── btrfs_dev_used
│       │   ├── id_btrfs_ready
│       │   ├── id_fs_type
│       │   ├── id_fs_usage
│       │   ├── id_fs_uuid
│       │   └── id_fs_uuid_sub
│       ├── mounted
│       └── path
├── pools
│   └── 1
│       ├── autostart
│       ├── enabled
│       ├── mounted
│       ├── mountpoint
│       ├── root
│       ├── type
│       ├── uuid
│       └── volume
│           ├── missing
│           ├── ready
│           │   └── 1
│           │       ├── disk
│           │       │   ├── id_ata_rotation_rate_rpm
│           │       │   ├── id_ata_sata
│           │       │   ├── id_ata_sata_signal_rate_gen1
│           │       │   ├── id_ata_sata_signal_rate_gen2
│           │       │   ├── id_model
│           │       │   ├── id_revision
│           │       │   ├── id_serial_short
│           │       │   └── id_wwn
│           │       ├── fs
│           │       │   ├── btrfs_devid
│           │       │   ├── btrfs_dev_size
│           │       │   ├── btrfs_dev_used
│           │       │   ├── id_btrfs_ready
│           │       │   ├── id_fs_type
│           │       │   ├── id_fs_usage
│           │       │   ├── id_fs_uuid
│           │       │   └── id_fs_uuid_sub
│           │       ├── mounted
│           │       └── path
│           ├── ready-by-devid
│           │   └── 1
│           ├── state
│           ├── total
│           ├── usage
│           │   ├── data
│           │   ├── metadata
│           │   └── systemdata
│           └── uuid
└── volumes
    ├── 63c3ee3d-f6e1-4049-b3b2-ba9bfba00077
    │   ├── missing
    │   │   └── 1
    │   ├── ready
    │   │   └── 2
    │   │       ├── disk
    │   │       │   ├── id_ata_rotation_rate_rpm
    │   │       │   ├── id_ata_sata
    │   │       │   ├── id_ata_sata_signal_rate_gen1
    │   │       │   ├── id_ata_sata_signal_rate_gen2
    │   │       │   ├── id_model
    │   │       │   ├── id_revision
    │   │       │   ├── id_serial_short
    │   │       │   └── id_wwn
    │   │       ├── fs
    │   │       │   ├── btrfs_devid
    │   │       │   ├── btrfs_dev_size
    │   │       │   ├── btrfs_dev_used
    │   │       │   ├── id_btrfs_ready
    │   │       │   ├── id_fs_type
    │   │       │   ├── id_fs_usage
    │   │       │   ├── id_fs_uuid
    │   │       │   └── id_fs_uuid_sub
    │   │       ├── mounted
    │   │       └── path
    │   ├── ready-by-devid
    │   │   └── 2
    │   ├── state
    │   ├── total
    │   └── uuid
    └── e33dc9e4-a24c-4f38-a5b7-aaa6f8abf952
        ├── missing
        ├── ready
        │   └── 1
        │       ├── disk
        │       │   ├── id_ata_rotation_rate_rpm
        │       │   ├── id_ata_sata
        │       │   ├── id_ata_sata_signal_rate_gen1
        │       │   ├── id_ata_sata_signal_rate_gen2
        │       │   ├── id_model
        │       │   ├── id_revision
        │       │   ├── id_serial_short
        │       │   └── id_wwn
        │       ├── fs
        │       │   ├── btrfs_devid
        │       │   ├── btrfs_dev_size
        │       │   ├── btrfs_dev_used
        │       │   ├── id_btrfs_ready
        │       │   ├── id_fs_type
        │       │   ├── id_fs_usage
        │       │   ├── id_fs_uuid
        │       │   └── id_fs_uuid_sub
        │       ├── mounted
        │       └── path
        ├── ready-by-devid
        │   └── 1
        ├── state
        ├── total
        ├── usage
        │   ├── data
        │   ├── metadata
        │   └── systemdata
        └── uuid

34 directories, 115 files
```