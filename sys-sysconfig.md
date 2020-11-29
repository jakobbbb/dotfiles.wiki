# System configuration

This folder contains some configuration files that are useful when
setting up a new system.

# Encryption

[LVM on LUKS](https://wiki.archlinux.org/index.php/Dm-crypt/Encrypting_an_entire_system#LVM_on_LUKS)

```
+-----------------------+-----------------------+-----------+
| /dev/mapper/Vols-swap | /dev/mapper/Vols-root | /boot     |
+-----------------------+-----------------------+-----------+
|               /dev/sda2 [LUKS2]               | /dev/sda1 |
+-----------------------+-----------------------+-----------+
```
