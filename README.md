Ansible role for local storage on Linux hosts
=========

This role manages local storage on Linux hosts: it creates partitions using `parted`, makes filesystems, and mounts them using `fstab`.


Requirements
------------

ansible-core 2.20 or newer (required for Python 3.14 on Ubuntu 26.04).

See `requirements.yml`.

From collection [ansible.posix](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/index.html), version 2.2.2:
- [mount](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/mount_module.html) module to configure mount points in `fstab`.

From collection [community.general](https://docs.ansible.com/projects/ansible/latest/collections/community/general/index.html), version 13.4.0:
- [filesystem](https://docs.ansible.com/projects/ansible/latest/collections/community/general/filesystem_module.html) module to create filesystems;
- [parted](https://docs.ansible.com/projects/ansible/latest/collections/community/general/parted_module.html) to create partitions using `parted`.

To install them:
```shell
ansible-galaxy collection install -r requirements.yml
```

Packages on the host: the role checks that `parted` and `e2fsprogs` are installed (it fails otherwise), and warns when `btrfs-progs` or `dosfstools` are missing (needed for `btrfs` and `vfat`). It doesn't install them: install them before running this role, for example with the variable `linux_packages` of the role `mcaliandro.linux`.


Role Variables
--------------

A description of the settable variables for this role (see `defaults/main.yml`). Names starting with `__` (in `vars/main.yml`) are internal: don't set them.

### Manage storage: disks and partitions
Use the `storage_disks` list to specify the partitioning structure to be applied on each attached disk.
This role needs these modules:
- [community.general.parted](https://docs.ansible.com/projects/ansible/latest/collections/community/general/parted_module.html) to configure partitions using `parted`;
- [community.general.filesystem](https://docs.ansible.com/projects/ansible/latest/collections/community/general/filesystem_module.html) to make filesystems;
- [ansible.posix.mount](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/mount_module.html) to configure mount points with `fstab`.

This example reports the complete list of mandatory and optional fields:
```yaml
storage_disks:
  - device: /dev/sdb
    part_table_type: gpt
    partitions:
      - number: 1
        start: 0%
        end: 100%
        fs_type: ext4
        fs_opts: -b 2048
        label: data
        mount_point: /mnt/data
        mount_opts: defaults
```

For each *storage_disks* entry:
- `device` (mandatory): the path of the device attached to the host, for example `/dev/sdb`;
- `part_table_type` (optional): the type of partition table used on the disk, accepted values: `gpt` (default), `msdos`;
- `partitions` (mandatory): the list of partitions to create on the disk.

For each *partitions* entry:
- `number` (mandatory): the number of the partition, an integer unique on the disk;
- `start` (optional): where the partition starts, as a percentage of the disk, for example `25%`;
- `end` (optional): where the partition ends, as a percentage of the disk, for example `75%`;
- `fs_type` (optional): the filesystem to create on the partition, accepted values: `btrfs`, `ext2`, `ext4`, `vfat`; leave it out for a partition without a filesystem;
- `fs_opts` (optional): the options to be passed to the `mkfs` command;
- `label` (optional, only with `fs_type`): the label of the filesystem, for example `data`;
- `mount_point` (optional, only with `fs_type`): where to mount the filesystem; the role adds it to fstab and mounts it;
- `mount_opts` (optional): the comma-separated mount options in fstab.

Defaults and limits:
- `number`: from 1 to 4 with `part_table_type: msdos` (no extended partitions), from 1 to 128 with `gpt`;
- `start` and `end`: percentages from `0%` to `100%`, decimals allowed, `start` lower than `end`; defaults `0%` and `100%`;
- `label`: letters, digits and `-`;
- `mount_opts`: default `defaults`.

**NOTES**:
- A partition with `fs_type` and no `mount_point` gets a filesystem but isn't mounted. Without `fs_type`, the partition gets no filesystem, and `label` or `mount_point` are refused.
- If `mount_point` specifies a path that is not present on the filesystem, the module `ansible.posix.mount` will create it.

A minimum required configuration is the following:
```yaml
storage_disks:
  - device: /dev/sdb
    partitions:
      - number: 1
        fs_type: ext4
        mount_point: /mnt/data
```


Dependencies
------------

None.


Example Playbook
----------------

```yaml
# Usage:
#   ansible-playbook -l <host/group> storage.yml
---
- name: Manage local storage
  hosts: all
  become: true

  roles:
    - mcaliandro.storage
```


Compatibility
-------------

This role has been tested on these Linux distributions:
- Debian 12/13
- Ubuntu 24.04/26.04

The RedHat family is compatible but untested.


License
-------

Apache License


Author Information
------------------

Created in 2026 by Matteo Caliandro, <mcaliandro.dev@gmail.com>
