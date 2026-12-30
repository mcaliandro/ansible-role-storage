# Testing this role with Molecule

Molecule tests the role on real machines: fresh virtual machines of every supported release, each with two extra empty disks.
**Molecule does not create or destroy them.** You provide them, list them in an inventory, run the tests, then throw them away.

```
provide fresh machines  ->  molecule test  ->  throw the machines away
```

A test only counts on machines that have never been used before: the role partitions and formats disks and changes `/etc/fstab`, so a second run on the same machines proves nothing.


## Requirements

On your workstation:
- [Molecule](https://ansible.readthedocs.io/projects/molecule/) and ansible-core;
- [ansible-lint](https://ansible.readthedocs.io/projects/lint/) and [yamllint](https://yamllint.readthedocs.io/), for the lint step;
- network access to Ansible Galaxy on the first run (Molecule installs the collections in `requirements.yml`).

Test machines, one per supported release (Debian 12, Debian 13, Ubuntu 24.04, Ubuntu 26.04):
- **fresh**: never used for a test (see [Fresh machines only](#fresh-machines-only));
- **throwaway**: the role erases and partitions disks; never point the tests at a machine you care about;
- reachable over SSH from your workstation, with key authentication;
- a user with passwordless `sudo`;
- Python 3 (any cloud image has it);
- **cloud-init** installed: `prepare.yml` waits for `cloud-init status --wait` before testing;
- network access to the distribution's package mirror (`prepare.yml` refreshes the package cache and installs `parted`, `e2fsprogs`, `btrfs-progs`, `dosfstools`, which the role needs);
- **three extra empty disks, 1 GiB each**, seen by the guest as `/dev/sdb`, `/dev/sdc` and `/dev/sdd` (root disk on `/dev/sda`); `/dev/sdb` needs a link in `/dev/disk/by-id/`, which `converge.yml` looks up and uses; `prepare.yml` makes a filesystem on the whole of `/dev/sdd`, which the role must refuse.


## Scenarios

| Scenario | Tests | Extra hardware |
|---|---|---|
| `default` | disks, partitions (GPT and msdos), filesystems (ext4, btrfs, vfat) and a partition without one, fstab mounts, refused input (`storage_disks`) | three empty disks, 1 GiB each (`/dev/sdb`, `/dev/sdc`, `/dev/sdd`) |

It runs on all four supported releases.


## Describe the machines: `inventory.yml`

Each scenario reads `molecule/<scenario>/inventory.yml`. The file is **not committed** (`.gitignore`): it describes your machines, not the role. Create it before the first run, one host per release:

```yaml
---
all:
  vars:
    ansible_user: <user with passwordless sudo>
    ansible_ssh_private_key_file: <path to the private key>
    # Throwaway machines get new host keys every time they are recreated:
    # don't check them and don't save them in ~/.ssh/known_hosts.
    ansible_ssh_common_args: >-
      -o StrictHostKeyChecking=no
      -o UserKnownHostsFile=/dev/null
      -o IdentitiesOnly=yes

  hosts:
    <debian12 machine>:
    <debian13 machine>:
    <ubuntu2404 machine>:
    <ubuntu2604 machine>:
```

Host names must resolve from your workstation; otherwise set `ansible_host: <address>` on each host.
Only disable host key checking for throwaway test machines.


## Run a test

From the role's root directory, with fresh machines listed in the inventory:

```shell
molecule test
```

The steps (`test_sequence` in `molecule.yml`):

| Step | What it does |
|---|---|
| `dependency` | installs the collections in `requirements.yml` |
| `destroy` | **destroys nothing**: there is no `destroy.yml`, so it only resets Molecule's own state |
| `syntax` | syntax check of `converge.yml` |
| `prepare` | waits for SSH and cloud-init, refuses used machines, marks them as used, installs the packages the role needs, makes a filesystem on the whole of `/dev/sdd` |
| `converge` | applies the role with the scenario's variables |
| `idempotence` | applies the role again: it must report **zero changed** tasks |
| `verify` | checks the result with plain Ansible asserts (`lsblk`, mounts, fstab) |
| `destroy` | resets Molecule's state again |

Then throw the machines away.

Known failure: the last check of `verify.yml` (filesystem labels) fails until labels are set through `mkfs` options. Every other check runs before it.


## Development loop

While working on a change, run the steps one at a time on the same machines:

```shell
molecule converge      # runs prepare the first time, then converge
molecule idempotence
molecule verify
```

Molecule remembers that `prepare` ran and skips it afterwards. **After replacing the machines with fresh ones, reset that state first**, or `prepare` is skipped:

```shell
molecule reset
```

A final `molecule test` on fresh machines is what counts.


## Rules

### Fresh machines only
`prepare.yml` writes a marker, `/var/lib/molecule-prepared`, and refuses any machine that already has it ("already used by a test"). Replace the machines with fresh ones and rerun.

### Never add a `destroy.yml`
The scenario has no `create.yml` or `destroy.yml` (`managed: false`): Molecule never touches the machines' lifecycle. A `destroy.yml` would run in the middle of every `molecule test`.

### Idempotence must be zero
The second converge must report no changed task. No `molecule-idempotence-notest` tags.

### Checks are plain Ansible
`verify.yml` uses `ansible.builtin.assert` (and the modules it needs to read the state). No Testinfra.

### Each scenario is self-contained
Each scenario has its own `prepare.yml`: the common part (wait for SSH and cloud-init, refuse used machines, write the marker) plus its own fixtures. `converge.yml` and `verify.yml` are kept in sync: what converge sets, verify checks.

### Never commit the inventory
`molecule/*/inventory.yml` and `molecule/*/molecule.log` are gitignored.


## Logs

Every Ansible step appends its output to `molecule/<scenario>/molecule.log` (gitignored), run after run. Molecule's own messages (step headers, the idempotence summary) are only on the terminal.


## Lint

A separate step, not part of `molecule test`:

```shell
ansible-lint
yamllint .
```

Both read their configuration from the role's root: `.ansible-lint` (profile `production`) and `.yamllint`.
