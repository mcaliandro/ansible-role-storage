Ansible role for local storage on Linux hosts
=========

This role manages local storage on Linux hosts: it creates partitions with `parted`, makes filesystems on them and mounts them through `fstab`.


Requirements
------------

On the control node:
- ansible-core 2.20 or newer (required for Python 3.14 on Ubuntu 26.04);
- the collections in `requirements.yml`:
  - [ansible.posix](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/index.html) 2.2.2, for the [mount](https://docs.ansible.com/projects/ansible/latest/collections/ansible/posix/mount_module.html) module (mount points in `fstab`);
  - [community.general](https://docs.ansible.com/projects/ansible/latest/collections/community/general/index.html) 13.4.0, for the [parted](https://docs.ansible.com/projects/ansible/latest/collections/community/general/parted_module.html) module (partitions) and the [filesystem](https://docs.ansible.com/projects/ansible/latest/collections/community/general/filesystem_module.html) module (filesystems).

  To install them:
  ```shell
  ansible-galaxy collection install -r requirements.yml
  ```

On the host:
- `parted`, `e2fsprogs`, `btrfs-progs` and `dosfstools`, always: the role doesn't install them and doesn't check for them, so install them before running it; a missing tool fails the run in the task that needs it.

  To install them:
  ```shell
  apt-get install parted e2fsprogs btrfs-progs dosfstools
  ```


Role Variables
--------------

The variables you can set are in `defaults/main.yml`, with their default values, and are described below.
The role checks them before it changes the host: a wrong value or a misspelled field stops the run.

### Partitions, filesystems and mounts
Use the list `storage_disks` to describe, for each disk attached to the host, the partitions to create, the filesystems to make on them and where to mount them.

This example uses every field:
```yaml
storage_disks:
  - device: /dev/sdb
    part_table_type: gpt
    partitions:
      - number: 1
        start: 0
        end: 100
        fs_type: ext4
        fs_opts: -b 2048
        label: data
        mount_point: /mnt/data
        mount_opts: defaults
```

Fields of each `storage_disks` entry:
- `device` (mandatory): the disk, by its kernel name (for example `/dev/sdb`) or by a `/dev/disk/by-id/…` or `/dev/disk/by-path/…` link to it;
- `part_table_type` (optional): the type of partition table on the disk, `gpt` or `msdos`;
- `partitions` (mandatory): the partitions to create on the disk, at least one.

Fields of each `partitions` entry:
- `number` (mandatory): the number of the partition;
- `start` (optional): where the partition starts, in percent of the disk;
- `end` (optional): where the partition ends, in percent of the disk;
- `fs_type` (optional): the filesystem to make on the partition, `btrfs`, `ext2`, `ext4` or `vfat`; leave it out for a partition without a filesystem;
- `fs_opts` (optional): options passed to `mkfs`;
- `label` (optional, only with `fs_type`): the label of the filesystem;
- `mount_point` (optional, only with `fs_type`): where to mount the filesystem; the role adds it to `fstab` and mounts it;
- `mount_opts` (optional): the comma-separated mount options in `fstab`.

Defaults and limits:
- `device`: a whole disk whose kernel name is `sd` or `vd` followed by letters, for example `sdb` or `vdaa`; other devices (NVMe, partitions, `/dev/mapper`, …) are refused;
- `part_table_type`: default `gpt`;
- `number`: an integer, unique on its disk, from 1 to 4 with `msdos` (no extended partitions) and from 1 to 128 with `gpt`;
- `start` and `end`: integers from `0` to `100`, with `start` lower than `end`, and no overlap with the other partitions of the disk; defaults `0` and `100`;
- `label`: letters, digits and `-`, at most 16 characters for `ext2`/`ext4`, 255 for `btrfs` and 11 for `vfat`; a label option in `fs_opts` takes precedence;
- `mount_opts`: default `defaults`.

A partition with `fs_type` and no `mount_point` gets a filesystem but isn't mounted.
A `mount_point` that doesn't exist on the host is created.
In `fstab`, each filesystem is mounted by its UUID.

A minimal configuration:
```yaml
storage_disks:
  - device: /dev/sdb
    partitions:
      - number: 1
        fs_type: ext4
        mount_point: /mnt/data
```

**WARNING**: a kernel name such as `/dev/sdb` follows the order in which the disks are detected, and can point to another disk after a reboot or after disks are attached or detached: the role would then partition and format that disk. Give each disk by a `/dev/disk/by-id/…` link, which stays the same.

**WARNING**: the role only partitions a disk that is empty or already has the requested `part_table_type`. It refuses a disk with another partition table or with a filesystem on the whole disk, because partitioning it would erase it. To reuse such a disk, wipe it by hand first (`wipefs -a <disk>`).

**WARNING**: the role only adds, it never removes. Removing an entry from `storage_disks` leaves the partition, its data and its `fstab` line on the host. If that partition is later deleted, its disk detached or its filesystem made again, the stale `fstab` line stops the host at boot, in emergency mode. To get rid of a partition, unmount it and remove its `fstab` line first (by hand, or with `ansible.posix.mount` and `state: absent`), then delete it or detach the disk. Changing `mount_point` also leaves the old line in `fstab`: remove it the same way.

**NOTE**: `start`, `end` and `label` apply only when a partition is created: the role never resizes a partition or relabels a filesystem, and it refuses a new partition that overlaps one already on the disk. To resize a partition, do it by hand, after a backup. To shrink an ext2/ext4 filesystem: unmount it, run `e2fsck -f`, shrink it with `resize2fs` to the new size, then shrink the partition. To grow one: grow the partition, then run `resize2fs` (ext2/ext4) or `btrfs filesystem resize max` (btrfs).

**NOTE**: `mount_opts` defaults to `defaults`. For a disk that can be detached, `defaults,nofail` avoids the stop at boot when the disk is missing, but then a missing disk goes unnoticed, and services write into the empty mount point on the root filesystem.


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


License
-------

Apache-2.0 (see `LICENSE`).


Author Information
------------------

Created in 2026 by Matteo Caliandro, <mcaliandro.dev@gmail.com>
