# The Model
(TBD)

# Commands

## mininas_pool_make_volume

```
mininas_pool_make_volume -p <pool number> -d <data mode> <slot number, 1..n>

eg: mininas_pool_make_volume -d single 1 2
```

* -d : 指定数据模式，可选single或者raid1；
* -p : 指定pool编号，不写默认为1；

该命令需要此时Pool没有mount；

不建议umount，成功的可能性很低；建议使用`mininas_pool_disable`命令先禁止pool（禁止systemd使用该Pool的mount point），重启之后再执行`mininas_pool_make_volume`命令。

该命令执行如果成功，会自动enable pool，包括开机自动运行，并自动mount新建的pool。

## mininas_pool_add_device
```
mininas_pool_add_device -p <pool number> <slot number, 1..n>

eg: mininas_pool_add_device 1 2
```

* -p: 指定pool编号，不写默认1

## mininas_pool_replace
```
mininas_pool_replace -p <pool number> -r '<missing devid, 1..n>' <slot number, 1..n>
mininas_pool_replace -p <pool number> -r "<missing devid, 1..n>" <slot number, 1..n>

eg: mininas_pool_replace -r '1 2' 3 4
eg: mininas_pool_replace -r "1 2" 3 4
```

* -p: 指定pool number，不写缺省为1
* -r: 指定被替换的磁盘的devid，注意不是slot number或者其他id，此时只有devid可用，在volume的missing文件夹内，是文件夹名或者符号链名（如果是符号链，指向的是文件夹）

单双引号均可，中间的数字用空格分割；

## mininas_pool_disable

```
mininas_pool_disable <pool number>

eg: mininas_pool_disable 1
```

* pool number: 如果不写，默认为1；

禁用一个Pool。

Systemd将mountpoint当服务管理；enable/disable的意思是服务可用与否；与是否自动开机运行不是一回事；开机自动运行在Systemd的概念上，是有一个系统启动或运行的target，requires或者wants这个mountpoint服务；

目前不对自动运行与否操作，mountpoint设置为开机运行服务；但可以enable/disable这个服务；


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
├── pools                                                   ---------access point
│   └── 1
│       ├── autostart
│       ├── enabled
│       ├── mounted
│       ├── mountpoint
│       ├── root -> /mnt/winsun
│       ├── type                                            ---------filesystem type,can be disappeared if no pools
│       ├── uuid                                            ---------volume uuid, can be disappeared if no pools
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
        ├── state                                            -----------(ready,missing,mismatch)
        ├── total                                            -----------number of disks
        ├── usage
        │   ├── data                                         -----------volume type like(single,raid1……)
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
│           ├── state      <-- missing or ready
│           ├── total      <-- total device numbers
│           ├── usage
│           │   ├── data             <-- data mode, single, raid0, raid1 etc.
│           │   ├── metadata         <-- metadata mode
│           │   └── systemdata       <-- systemdata mode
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