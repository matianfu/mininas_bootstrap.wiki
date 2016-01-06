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
