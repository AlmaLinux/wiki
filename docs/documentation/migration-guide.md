---
title: "Migration Guide"
---

# AlmaLinux Migration Guide

This guide describes how to convert your operating system to AlmaLinux using the [AlmaLinux Migration tool](https://github.com/AlmaLinux/almalinux-deploy).

What OSes can be converted:

- CentOS 8
- CentOS Stream 8, 9, 10
- Miracle Linux 8, 9
- Oracle Linux 8, 9, 10
- RHEL 8, 9, 10
- Rocky Linux 8, 9, 10
- Virtuozzo Linux (VZLinux) 8, 9

This tool also supports cPanel, Plesk and DirectAdmin panels.

The minimal supported version of EL8 operating systems is 8.4. In case your OS version is lower, please, upgrade it.

:::tip
It's recommended to have a backup or snapshot of your system. There'll be a restore point if something goes wrong.
:::

::: warning
Make sure you are using reliable console access to your system. It's recommended that the migration tool is run from inside main console or via ssh.
:::

::: warning
Ensure that the `/boot` partition has sufficient available space. The new AlmaLinux kernel installs alongside existing versions rather than replacing them. A 512 Mb partition is ok to accommodate three kernel versions.
:::

::: warning
The `rpm-4.19.1.1-30.el10` package of CentOS Stream 10 can't read some AlmaLinux packages. If your system has it installed, [downgrade the rpm package](#downgrading-the-rpm-package) before running the migration tool.
:::

## Migrating using AlmaLinux public repositories (Online Systems)

These steps are suitable for standard migrations on online systems that can access official AlmaLinux repositories during the migration process.

Convert your EL8, EL9 or EL10 system to AlmaLinux using CLI:

- Run the following command to update your operating system if needed:

  ```
  sudo dnf update -y
  ```

- If you are migrating from CentOS Stream 10, check whether you need to [downgrade the rpm package](#downgrading-the-rpm-package).

- Run the following command to download [almalinux-deploy.sh](https://github.com/AlmaLinux/almalinux-deploy/blob/master/almalinux-deploy.sh) script:
  ```
  curl -O https://raw.githubusercontent.com/AlmaLinux/almalinux-deploy/master/almalinux-deploy.sh
  ```
- Run the script:
  ```
  sudo bash almalinux-deploy.sh
  ```
- Check the output for any errors. If the conversion went without any issues, you'll see that `Migration to AlmaLinux is completed` in the output.
- Reboot the system to boot with AlmaLinux kernel:
  ```
  sudo reboot
  ```
- Ensure that your system was successfully converted:
  - Check the release file:
    ```
    $ cat /etc/redhat-release
    AlmaLinux release 8.7 (Stone Smilodon)
    ```
  - Check that the system boots with AlmaLinux kernel by default:
    ```
    $ sudo grubby --info DEFAULT | grep AlmaLinux
    title="AlmaLinux (4.18.0-425.3.1.el8.x86_64) 8.7 (Stone Smilodon)"
    ```

## Migrating an air-gapped machine

These steps are recommended for migrating air-gapped machines that have no internet connection but have network access to a private mirror or access to a data storage device with a mirror.

The process involves at least two hosts:

- A system with internet access to create a local AlmaLinux mirror or to store the mirror on a data storage device.
- The target system that will be migrated.

### Requirements

To migrate an air-gapped machine, you have to create a local mirror to receive updates. For this purpose, the recommended storage space is at least 500GB per major version.

### Create a local, private AlmaLinux mirror

**These steps are to be performed on a host with Internet access.**

The `rsync` tool can be used to create a mirror.

- Synchronize with the official AlmaLinux mirror via `rsync`:
  ```shell
  /usr/bin/rsync -avSH --exclude='.~tmp~' --delete-delay --delay-updates rsync://rsync.repo.almalinux.org/almalinux/ /example-almalinux-mirror/
  ```
- If needed, create a cron task to sync your mirror periodically (we recommend updating the mirror every 3 hours):
  ```shell
  0 */3 * * * sleep $(((RANDOM\%3500)+1)) && /usr/bin/flock -n /var/run/almalinux_rsync.lock -c "/usr/bin/rsync -avSH --exclude='.~tmp~' --delete-delay --delay-updates rsync://rsync.repo.almalinux.org/almalinux/ /example-almalinux-mirror/"
  ```
  The `/example-almalinux-mirror/` can be located on an external data storage device, so the device can be used on systems that don’t have direct access to the mirror you created.
  :::warning
  Don't forget to replace /example-almalinux-mirror/ directory with the directory you need.
  :::

### If the local mirror is on a device storage

If there's no access to a private mirror or the internet, you'll have to use a data storage device with a local private mirror created using the steps above. Ensure the device with the mirror is directly accessible to the migrating system, for example, by mounting it to the `/opt` directory.

Make sure the mirror on the device follows the AlmaLinux repository directory structure. Example for AlmaLinux 8, x86-64 arch:

```
/opt
├── almalinux-release-latest-8.x86_64.rpm
├── RPM-GPG-KEY-AlmaLinux-8
└── 8
    ├── AppStream
    │   └── x86_64
    │       └── os
    │           ├── Packages
    │           └── repodata
    ├── BaseOS
    │   └── x86_64
    │       └── os
    │           ├── Packages
    │           └── repodata
    ├── PowerTools
    .   └── x86_64
    .       └── os
    .           ├── Packages
                └── repodata
```

where:

- `Packages` - folder with corresponding repository, all packages
- `repodata` - folder with repository metadata

Note, it's mandatory you download the `almalinux-release` package and public GPG key corresponding to your release, like `almalinux-release-latest-8.x86_64.rpm` and `RPM-GPG-KEY-AlmaLinux-8` for AlmaLinux 8 x86_64, from https://repo.almalinux.org/almalinux/ and place them into the root of `/opt`.

### Perform the migration

**These steps are to be performed on the target system that will be migrated.**

Convert your EL8, EL9 or EL10 system to AlmaLinux using CLI:

- It's highly recommended that your operating system have all the most recent packages.

- If you are migrating from CentOS Stream 10, check whether you need to [downgrade the rpm package](#downgrading-the-rpm-package).

- The [almalinux-deploy.sh](https://github.com/AlmaLinux/almalinux-deploy/blob/master/almalinux-deploy.sh) script is available on your system.

- Run the script using one of the following methods:
  - If your AlmaLinux private local mirror is accessible via network, for example, at http://mirror.example.com/example-almalinux-mirror:

  ```
  sudo bash almalinux-deploy.sh --local-repo=http://mirror.example.com/example-almalinux-mirror
  ```

  - If your AlmaLinux private mirror is stored locally in the file-system, for example, in the `/opt` directory:

  ```
  sudo bash almalinux-deploy.sh --local-repo=file:///opt
  ```

- Check the output for any errors. If the conversion went without any issues, you'll see that `Migration to AlmaLinux is completed` in the output.
- Reboot the system to boot with AlmaLinux kernel:
  ```
  sudo reboot
  ```
- Ensure that your system was successfully converted:
  - Check the release file:
    ```
    $ cat /etc/redhat-release
    AlmaLinux release 8.7 (Stone Smilodon)
    ```
  - Check that the system boots with AlmaLinux kernel by default:
    ```
    $ sudo grubby --info DEFAULT | grep AlmaLinux
    title="AlmaLinux (4.18.0-425.3.1.el8.x86_64) 8.7 (Stone Smilodon)"
    ```

## Migrating from CentOS versions lower than 8.4

There are a few additional moments when you are converting your CentOS System.
CentOS 8.4 or 8.5 is required to convert to AlmaLinux. If your CentOS version is lower, it is recommended to update it to 8.5 before converting to AlmaLinux. Though, it's not necessary if your CentOS version is at least CentOS 8.4.

- As of January 31, 2022, the CentOS 8 mirror lists are offline. To successfully perform `dnf update -y` you need to update your `dnf` config files to point to a valid mirror. You can use the following `sed` commands for convenience to restore dnf to a functional state that will let you update to 8.5 and subsequently AlmaLinux.

```
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[baseos\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/BaseOS/$basearch/os' /etc/yum.repos.d/CentOS-Linux-BaseOS.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[appstream\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/AppStream/$basearch/os' /etc/yum.repos.d/CentOS-Linux-AppStream.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[cr\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/ContinuousRelease/$basearch/os' /etc/yum.repos.d/CentOS-Linux-ContinuousRelease.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[devel\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/Devel/$basearch/os' /etc/yum.repos.d/CentOS-Linux-Devel.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[extras\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/extras/$basearch/os' /etc/yum.repos.d/CentOS-Linux-Extras.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[fasttrack\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/fasttrack/$basearch/os' /etc/yum.repos.d/CentOS-Linux-FastTrack.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[ha\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/HighAvailability/$basearch/os' /etc/yum.repos.d/CentOS-Linux-HighAvailability.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[plus\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/centosplus/$basearch/os' /etc/yum.repos.d/CentOS-Linux-Plus.repo
sudo sed -i -e '/mirrorlist=http:\/\/mirrorlist.centos.org\/?release=$releasever&arch=$basearch&repo=/ s/^#*/#/' -e '/baseurl=http:\/\/mirror.centos.org\/$contentdir\/$releasever\// s/^#*/#/' -e '/^\[powertools\]/a baseurl=https://mirror.rackspace.com/centos-vault/8.5.2111/PowerTools/$basearch/os' /etc/yum.repos.d/CentOS-Linux-PowerTools.repo
```

:::tip
Alternatively, you can use the `-f` flag to handle this for you when running the [almalinux-deploy.sh](https://github.com/AlmaLinux/almalinux-deploy/blob/master/almalinux-deploy.sh) script:

```
sudo bash almalinux-deploy.sh -f
```

:::

- Run the following command to update your operating system:

```
sudo dnf update -y
```

- Reboot the system after the updating:

```
sudo reboot
```

- Run the following command to download [almalinux-deploy.sh](https://github.com/AlmaLinux/almalinux-deploy/blob/master/almalinux-deploy.sh) script:

```
curl -O https://raw.githubusercontent.com/AlmaLinux/almalinux-deploy/master/almalinux-deploy.sh
```

- Run the script:

```
sudo bash almalinux-deploy.sh
```

- Ensure that your system was successfully converted:
  - check the release file

  ```
  $ cat /etc/redhat-release
  AlmaLinux release 8.7 (Stone Smilodon)
  ```

  - check that the system boots with AlmaLinux kernel by default

  ```
  $ sudo grubby --info DEFAULT | grep AlmaLinux
  title="AlmaLinux (4.18.0-425.3.1.el8.x86_64) 8.7 (Stone Smilodon)"
  ```

## Downgrading the rpm package

The `rpm-4.19.1.1-30.el10` package of CentOS Stream 10 can't read some AlmaLinux packages, including `almalinux-release`, so neither `rpm` nor `dnf` can install them. The previous version, `rpm-4.19.1.1-29.el10`, doesn't have this problem. See the [almalinux-deploy issue #282](https://github.com/AlmaLinux/almalinux-deploy/issues/282) for details.

On an affected system the migration tool stops before changing anything:

```
Check rpm reads almalinux-release package                             ERROR
    rpm-4.19.1.1-30.el10.x86_64 can't read almalinux-release-latest.rpm, AlmaLinux packages can't be installed
```

To migrate such a system, downgrade `rpm` first:

- Check the installed `rpm` version:

  ```
  $ rpm -q rpm
  rpm-4.19.1.1-30.el10.x86_64
  ```

  If you have any other version, you don't need to downgrade.

- Downgrade `rpm` together with all the packages built from the same source, like `rpm-libs` and `python3-rpm`, to `4.19.1.1-29.el10`:

  ```
  sudo dnf downgrade $(rpm -qa --qf '%{NAME} %{SOURCERPM}\n' | awk -v srpm="$(rpm -q --qf '%{SOURCERPM}' rpm)" '$2 == srpm {print $1"-4.19.1.1-29.el10"}')
  ```

  On an air-gapped system, download the `4.19.1.1-29.el10` builds of these packages from the [CentOS Stream 10 BaseOS repository](https://mirror.stream.centos.org/10-stream/BaseOS/) on a connected machine, copy them to the system, and run `sudo dnf downgrade ./*.rpm` in that directory.

- Check that `rpm` was downgraded:

  ```
  $ rpm -q rpm
  rpm-4.19.1.1-29.el10.x86_64
  ```

- Run the migration tool as described in this guide. Don't run `sudo dnf update` in between, as it updates `rpm` back.

:::warning
The older `rpm` version doesn't include the security fixes of the newer one. Downgrade it right before the migration. During the migration, `rpm` is replaced with the AlmaLinux package.
:::

## Get Help

For more help and assistance reach out to us in the ~migration channel on the [AlmaLinux Community Chat](https://chat.almalinux.org/almalinux/channels/migration).
