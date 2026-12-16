---
title: "ELevate Changelog"
---

# ELevate Changelog

**Note**, this changelog only includes updates made from 2024-09-24 onwards, and does not include any changes made prior to this date.

## 2026-12-16

Released to Stable:

#### Leapp Repository

- `leapp-upgrade-el8toel9` and `leapp-upgrade-el9toel10` 0.25.0-2.elevate.3 (released to Testing on 2026-12-10):
  - Remove dracut's LVM udev rules (`64-lvm.rules`) from the upgrade initramfs, so that all logical volumes are activated by the LVM autoactivation rules. This is the upstream fix [(33cbdfa7711737cc70e1d123e605db3139b252c5)](https://github.com/oamg/leapp-repository/commit/33cbdfa7711737cc70e1d123e605db3139b252c5) of the emergency shell on systems with LVM on top of MD RAID ([oamg/leapp-repository#1590](https://github.com/oamg/leapp-repository/issues/1590))
  - The ELevate own fix of the same problem (dropping the inherited `rd.lvm.lv` kernel arguments from the upgrade boot entry) is reverted as superseded. The `rd.lvm.lv` arguments are kept on the kernel command line of the upgraded system again

#### Leapp Data

- `leapp-data` 0.14-4.20261013 (upgrades from EL8 and EL9) and `leapp-data` 0.6-16.20241127 (upgrades from CentOS 7), released to Testing on 2026-11-26:
  - Leapp data updated to the upstream state [(f58a265b498317742927826c5d5ee75e09a26e8e)](https://github.com/oamg/leapp-repository/commit/f58a265b498317742927826c5d5ee75e09a26e8e): PES events (including the 9.10 and 10.4 ones) and device driver deprecation data (0.14-4 only)
  - Vendor **MariaDB**: the `el8-mariadb-main`, `el9-mariadb-main` and `el10-mariadb-main` target repositories are switched to `dlm.mariadb.com`. It fixes the upgrade failure `Failed to download metadata for repo 'el8-mariadb-main'` (`el9-mariadb-main`, `el10-mariadb-main`) on systems with the MariaDB repository enabled: the `11.rolling` and `12.rolling` series are not provided by `mirror.mariadb.org` anymore

## 2026-12-10

Released to Testing:

#### Leapp Repository

- `leapp-upgrade-el8toel9` and `leapp-upgrade-el9toel10` 0.25.0-2.elevate.3:
  - Remove dracut's LVM udev rules (`64-lvm.rules`) from the upgrade initramfs, so that all logical volumes are activated by the LVM autoactivation rules. This is the upstream fix [(33cbdfa7711737cc70e1d123e605db3139b252c5)](https://github.com/oamg/leapp-repository/commit/33cbdfa7711737cc70e1d123e605db3139b252c5) of the emergency shell on systems with LVM on top of MD RAID ([oamg/leapp-repository#1590](https://github.com/oamg/leapp-repository/issues/1590))
  - The ELevate own fix of the same problem (dropping the inherited `rd.lvm.lv` kernel arguments from the upgrade boot entry) is reverted as superseded. The `rd.lvm.lv` arguments are kept on the kernel command line of the upgraded system again

## 2026-11-26

Released to Testing:

#### Leapp Data

- `leapp-data` 0.14-4.20261013 (upgrades from EL8 and EL9):
  - Leapp data updated to the upstream state [(f58a265b498317742927826c5d5ee75e09a26e8e)](https://github.com/oamg/leapp-repository/commit/f58a265b498317742927826c5d5ee75e09a26e8e): PES events (including the 9.10 and 10.4 ones) and device driver deprecation data
  - Vendor **MariaDB**: the `el9-mariadb-main` and `el10-mariadb-main` target repositories are switched to `dlm.mariadb.com`
- `leapp-data` 0.6-16.20241127 (upgrades from CentOS 7):
  - Vendor **MariaDB**: the `el8-mariadb-main` target repository is switched to `dlm.mariadb.com`
- The Vendor **MariaDB** change fixes the upgrade failure `Failed to download metadata for repo 'el8-mariadb-main'` (`el9-mariadb-main`, `el10-mariadb-main`) on systems with the MariaDB repository enabled: the `11.rolling` and `12.rolling` series are not provided by `mirror.mariadb.org` anymore

## 2026-11-17

Released to Stable (the ELevate 0.25.0 line, released to Testing on 2026-11-04):

#### Leapp Repository

- Update to the upstream 0.25.0-2 version, with the ELevate vendors patch rebased on [v0.25.0](https://github.com/oamg/leapp-repository/releases/tag/v0.25.0) and upstream commits synced up to [9c3f807ea918d662c7f291c089f23e63f9948f4e](https://github.com/oamg/leapp-repository/commit/9c3f807ea918d662c7f291c089f23e63f9948f4e)
- Upgrade from the target OS installation ISO (`leapp upgrade --iso`) is supported for AlmaLinux, see [Upgrading air-gapped systems using the target OS installation ISO](/elevate/ELevating-CentOS7-to-AlmaLinux-10#upgrading-air-gapped-systems-using-the-target-os-installation-iso)
- Drop the inherited `rd.lvm.lv` kernel arguments from the upgrade boot entry: fixes the emergency shell on systems with LVM on top of MD RAID, where only the root and swap logical volumes were activated in the upgrade initramfs ([oamg/leapp-repository#1590](https://github.com/oamg/leapp-repository/issues/1590))
- Accept custom target repositories in the basic target OS repositories check: fixes the "Cannot find required basic target OS repositories" inhibitor on systems managed by Foreman/Katello or private mirrors
- Count the upgrade kernel, initramfs and HMAC files left in `/boot` by a failed upgrade attempt as available space in the `/boot` check ([oamg/leapp-repository#1311](https://github.com/oamg/leapp-repository/issues/1311))
- Fix CVE-2026-75092 (`scanmysql` executes the MySQL query under the `mysql` user)
- Remove the AlmaLinux 9.7 source upgrade path
- Repository mapping data format 2.0.0
- CentOS 7 upgrade path (`leapp-upgrade-el7toel8` 0.21.0-5.elevate.6): inhibit the upgrade to an OS of a different vendor (e.g. CentOS 7 to AlmaLinux 8) when Secure Boot is enabled. The upgrade kernel is signed by the target OS vendor and is refused by the bootloader of the installed OS with the `invalid signature` error after the reboot, see [ELevate Frequent Issues](/elevate/ELevate-frequent-issues#the-upgrade-entry-fails-to-boot-with-invalid-signature-when-secure-boot-is-enabled) ([AlmaLinux/leapp-repository#159](https://github.com/AlmaLinux/leapp-repository/issues/159))

#### Leapp Data

- Leapp data updated to the upstream state of leapp-repository 0.25.0 [(d3e247addef3cab1dd54c034ad45251f2a731964)](https://github.com/oamg/leapp-repository/commit/d3e247addef3cab1dd54c034ad45251f2a731964)
- Data stream version 5.0, repository mapping version format 2.0.0 (including the vendors data)
- New data packages for the AlmaLinux 9 to AlmaLinux 10 **x86_64_v2** and AlmaLinux Kitten 10 **x86_64_v2** upgrades: `leapp-data-almalinux-x86_64_v2` and `leapp-data-almalinux-kitten-x86_64_v2`, see [Upgrading AlmaLinux 9 to AlmaLinux 10 x86_64_v2](/elevate/ELevating-CentOS7-to-AlmaLinux-10#upgrading-almalinux-9-to-almalinux-10-x86-64-v2)
- Vendor **EPEL**:
  - enabled for the AlmaLinux 9 to AlmaLinux 10 / AlmaLinux Kitten 10 **x86_64_v2** upgrades (`epel-release` is upgraded to `epel-release-almalinux-altarch`)
  - `epel_pes.json_template` refreshed from the current EPEL repodata for the 7to8, 8to9 and 9to10 paths (x86_64, aarch64, ppc64le, s390x)
  - use the bundled `epel.gpg` key for the AlmaLinux 10 and AlmaLinux Kitten 10 x86_64_v2 repositories
- Drop the 9.9 `samba-common-libs` split PES event for AlmaLinux: fixes the dnf transaction check failure on 9.8 -> 10.x upgrades with `libsmbclient` installed ([AlmaLinux/leapp-data#198](https://github.com/AlmaLinux/leapp-data/pull/198))
- Remove the `rhel-hpc` package events (all distributions)

#### Leapp Framework

- Update to the upstream 0.21.0 version (leapp framework 6.6)

## 2026-11-12

Released to Testing (CentOS 7 upgrade path):

#### Leapp Repository

- `leapp-upgrade-el7toel8` 0.21.0-5.elevate.6: inhibit the upgrade to an OS of a different vendor (e.g. CentOS 7 to AlmaLinux 8) when Secure Boot is enabled. The upgrade kernel is signed by the target OS vendor and is refused by the bootloader of the installed OS with the `invalid signature` error after the reboot, see [ELevate Frequent Issues](/elevate/ELevate-frequent-issues#the-upgrade-entry-fails-to-boot-with-invalid-signature-when-secure-boot-is-enabled) ([AlmaLinux/leapp-repository#159](https://github.com/AlmaLinux/leapp-repository/issues/159))

## 2026-11-04

Released to Testing (the ELevate NG 0.25.0 line is promoted):

#### Leapp Repository

- Update to the upstream 0.25.0-2 version, with the ELevate vendors patch rebased on [v0.25.0](https://github.com/oamg/leapp-repository/releases/tag/v0.25.0) and upstream commits synced up to [9c3f807ea918d662c7f291c089f23e63f9948f4e](https://github.com/oamg/leapp-repository/commit/9c3f807ea918d662c7f291c089f23e63f9948f4e)
- Upgrade from the target OS installation ISO (`leapp upgrade --iso`) is supported for AlmaLinux, see the [ELevate NG Testing Guide](/elevate/ELevate-NG-testing-guide#upgrading-air-gapped-systems-using-the-target-os-installation-iso)
- Drop the inherited `rd.lvm.lv` kernel arguments from the upgrade boot entry: fixes the emergency shell on systems with LVM on top of MD RAID, where only the root and swap logical volumes were activated in the upgrade initramfs ([oamg/leapp-repository#1590](https://github.com/oamg/leapp-repository/issues/1590))
- Accept custom target repositories in the basic target OS repositories check: fixes the "Cannot find required basic target OS repositories" inhibitor on systems managed by Foreman/Katello or private mirrors
- Count the upgrade kernel, initramfs and HMAC files left in `/boot` by a failed upgrade attempt as available space in the `/boot` check ([oamg/leapp-repository#1311](https://github.com/oamg/leapp-repository/issues/1311))
- Fix CVE-2026-75092 (`scanmysql` executes the MySQL query under the `mysql` user)
- Remove the AlmaLinux 9.7 source upgrade path
- Repository mapping data format 2.0.0

#### Leapp Data

- Leapp data updated to the upstream state of leapp-repository 0.25.0 [(d3e247addef3cab1dd54c034ad45251f2a731964)](https://github.com/oamg/leapp-repository/commit/d3e247addef3cab1dd54c034ad45251f2a731964)
- Data stream version 5.0, repository mapping version format 2.0.0 (including the vendors data)
- New data packages for the AlmaLinux 9 to AlmaLinux 10 **x86_64_v2** and AlmaLinux Kitten 10 **x86_64_v2** upgrades: `leapp-data-almalinux-x86_64_v2` and `leapp-data-almalinux-kitten-x86_64_v2`
- Vendor **EPEL**:
  - enabled for the AlmaLinux 9 to AlmaLinux 10 / AlmaLinux Kitten 10 **x86_64_v2** upgrades (`epel-release` is upgraded to `epel-release-almalinux-altarch`)
  - `epel_pes.json_template` refreshed from the current EPEL repodata for the 7to8, 8to9 and 9to10 paths (x86_64, aarch64, ppc64le, s390x)
  - use the bundled `epel.gpg` key for the AlmaLinux 10 and AlmaLinux Kitten 10 x86_64_v2 repositories
- Drop the 9.9 `samba-common-libs` split PES event for AlmaLinux: fixes the dnf transaction check failure on 9.8 -> 10.x upgrades with `libsmbclient` installed ([AlmaLinux/leapp-data#198](https://github.com/AlmaLinux/leapp-data/pull/198))
- Remove the `rhel-hpc` package events (all distributions)

#### Leapp Framework

- Update to the upstream 0.21.0 version (leapp framework 6.6)

## 2026-09-16

Released to Stable:

#### Leapp Repository

- Fix CVE-2026-75092: the `scanmysql` actor executes the MySQL query under the `mysql` user [(97741cd9078f87c9263b95f4e76f75742667daa3)](https://github.com/oamg/leapp-repository/commit/97741cd9078f87c9263b95f4e76f75742667daa3)

## 2026-08-27

Released to Stable:

#### Leapp Data

- Update device driver deprecation data:
  - walk AlmaLinux 9.8 and 10.2 release notes (in addition to 8.10) so devices re-enabled by AlmaLinux are marked available in EL10 (previously only 8.10 and 9.6 were walked and no device was ever marked available in 10)
  - fixes false "unsupported device" inhibitor on 9 -> 10 upgrades, e.g. Broadcom / LSI SAS2008 Fusion-MPT SAS-2 (`0x1000:0x0072`, `mpt3sas`)
- Vendor **MariaDB**: drop legacy 2010 key, keep current signing key only

## 2026-05-26

Released to Stable:

#### Leapp Repository

- Update to the upstream 0.24.0 version [(34aeae1e023e61345a1bb020b42231a79a0be4a8)](https://github.com/oamg/leapp-repository/commit/34aeae1e023e61345a1bb020b42231a79a0be4a8)
- Update upgrade path for almalinux: 9.8 -> 10.2
- Setup repomap handler - combine all RepositoriesMapping messages (main + vendor, EL8 and EL9)

#### Leapp Data

- Leapp data updated to [the latest upstream state (7fa270f33a73abe77af863598914b3e6c0c3219c)](https://github.com/oamg/leapp-repository/commit/7fa270f33a73abe77af863598914b3e6c0c3219c).
- Data stream version 4.2
- Vendor **EPEL**:
  - refresh `epel_pes.json_template` from current EPEL repodata for 8to9 and 9to10
- Vendor **Microsoft**: re-enable the vendor
  - Bundle both Microsoft signing keys in `microsoft.gpg`: `BE1229CF` (used for el8/el9 packages) and `F748182B` (used for el10 packages)
  - Switch `microsoft.repo.el{8,9,10}` `gpgkey` to a local `file://` URL pointing at the bundled key

#### Leapp Framework

- Update to the upstream 0.20.0-2 version
- Cockpit interface for Leapp new RPM package for EL9

## 2026-04-15

Released to NG:

#### Leapp Repository

- Enable upgrades:
  - AlmaLinux 9 to Almalinux 10 **x86_64_v2**
  - AlmaLinux 9 to Almalinux Kitten **x86_64_v2**
- Update to the upstream 0.24.0 version [(87c192519e8764f59516cca563816f062428a533)](https://github.com/oamg/leapp-repository/commit/87c192519e8764f59516cca563816f062428a533).

#### Leapp Data

- New data packages:
  - `leapp-data-almalinux-x86_64_v2`, includes PES data for AlmaLinux 10 **x86_64_v2** and **EPEL** vendor
  - `leapp-data-almalinux-kitten-x86_64_v2`, includes PES data for AlmaLinux Kitten **x86_64_v2** and **EPEL** vendor

## 2026-04-09

Released to Stable:

#### Leapp Data

- Vendor **KernelCare**: add `44c25eb080935b88` SIG key
- Vendor **Nginx**: add `2fd21310b49f6b46` SIG key

## 2026-03-19

Released to Stable:

#### Leapp Data

- Vendor **PostgreSQL**:
- add _PostgreSQL 18 for EL_ repositories, 8 to 9 upgrade path
- include `ppc64le` architecture where it is available
- switch _PostgreSQL 13 for EL_ repositories into `yum-archive.postgresql.org`

## 2026-02-23

Released to Stable:

#### Leapp Data

- Vendor **MariaDB**:
  - change domain into _mirror.mariadb.org_ and set path in baseurl for `mariadb-main` repository
  - set baseurl to https://mirror.mariadb.org/yum/11.rolling/rhel/$releasever/$basearch (EL7 only)

#### Leapp Repository

- Update ELevate patch: setup repomap handler - combine all `RepositoriesMapping` messages (main + vendor, EL7 only)

## 2026-01-27

Released to Stable:

#### Leapp Data

- Vendor **PostgreSQL**:
  - remove _Supplementary ucommon RPMs_ (sysupdates) repositories
  - switch _PostgreSQL 12 for RHEL / CentOS_ repositories into `yum-archive.postgresql.org`

## 2025-11-18

Released to Stable:

#### Leapp Framework

- Update to the upstream 0.20.0 version [(209a1dbc61b319d64abd0eff23a21d8cdbf08882)](https://github.com/oamg/leapp/commit/209a1dbc61b319d64abd0eff23a21d8cdbf08882).

#### Leapp Repository

- Update to the upstream 0.23.0 version [(c86de9a8c52d6f1279aba4a9b0d5f169cbbcc720)](https://github.com/oamg/leapp-repository/commit/c86de9a8c52d6f1279aba4a9b0d5f169cbbcc720).

#### Leapp Data

- Update all data into stream 4.0.
- Update all repomap files into new format version 1.3.0.

## 2025-11-03

Released to Stable:

#### PES data updates

- New Vendor **elevate** - ELevate enables upgrades between major versions of RHEL derivatives. Enabled for all upgrade paths
- Enable Vendors for 9 to 10 upgrade:
  - **nginx**
  - **kernelcare**
  - **mariadb** (without MaxScale and Tools repositories)
  - **imunify**
  - **imunify360-alt-php**
- Vendor **kernelcare** use `el-sig202505` repository
- Vendor **imunify**: update rpm GPG key, correct EL9 `imunify360-testing` repository baseurl, update packages SIGs
- Vendor **imunify360-alt-php** update rpm GPG key, update packages SIGs

#### ELevate release package

- Use `$releasever` instead of `%{rhel}` in `baseurl`

## 2025-08-20

Released to Stable:

#### PES data updates

- Leapp data updated to [the latest upstream state (300e1579c28d630a9c0be2599083a79d441cc6b2)](https://github.com/oamg/leapp-repository/commit/300e1579c28d630a9c0be2599083a79d441cc6b2).
- Vendor **KernelCare**: use local GPG key instead of remote one
- Vendor **MariaDB**: switch into `12.rolloing` repository

#### Leapp Framework

- Fix version to `0.19.0` as expected

## 2025-07-30

Released to Stable:

#### PES data updates

- Leapp data updated to [the latest upstream state (93cae9c88e964d6485ad8314ae65deb0ab676862)](https://github.com/oamg/leapp-repository/commit/93cae9c88e964d6485ad8314ae65deb0ab676862).

## 2025-07-14

Released to Stable:

#### PES data updates

- New vendor, **TuxCare**
  - add `alt-common` repository - alt common Extended Lifecycle Support by TuxCare

## 2025-06-05

Released from Testing to Stable:

#### General updates

- Leapp data updated to [the latest upstream state (ffd6d8e456484630f99d98d5bff955914af02aa5)](https://github.com/oamg/leapp-repository/commit/ffd6d8e456484630f99d98d5bff955914af02aa5).
- Leapp version updated to `0.22.0-3.elevate.1`.

#### PES data updates

- Add support for:
  - **AlmaLinux release 10.0**
  - **AlmaLinux Kitten release 10**
  - **CentOS Stream release 10**
- Install rpm public GPG key(s) into distro specific path
- Device driver deprecation data:
  - leapp-repository sha 9c621a91199c093f603ef30ba3daf59010c20e47
- PES data, `pes-events.json` leapp-repository sha ffd6d8e456484630f99d98d5bff955914af02aa5
  - updated 9to10 data
  - solve valgrind-docs, valgrind-scripts with valgrind package conflicts during 8to9 upgrade
- PES data, `config.json`:
  - add libreport-rhel-anaconda-bugzilla (except centos) to the removable packages list, with scenarios: 9to9, 9to10
  - add redhat-flatpak-repo, redhat-flatpak-preinstall-firefox, redhat-flatpak-preinstall-thunderbird to the removable packages list, with scenarios: 9to10

#### Leapp code enhancements

- Leapp code updated to [the latest upstream state (ffd6d8e456484630f99d98d5bff955914af02aa5)](https://github.com/oamg/leapp-repository/commit/ffd6d8e456484630f99d98d5bff955914af02aa5).
- Minor updates in generated reports
- Resolves: RHEL-67621, RHEL-67719, RHEL-16881
- Require leapp-framework >= 6.1
- Simplified use of the LiveMode experimental feature with additional enhancements
- Fix the check of deprecated PCI devices and drivers
- Add RHEL 9.7 product certificates
- Gracefully handle CentOS OS versioning style
- Introduced the --enable-experimental-feature to simplify use of experimental features
- Manage RPM GPG keys during the upgrade respecting used linux distributions
- Minor fixes in reports
- Prevent a crach during post-upgrade phases when no custom SELinux modules needs to be migrated
- Update leapp upgrade data files
- Resolves: RHEL-53801, RHEL-77945, RHEL-84978

#### Vendor-Specific Changes

- Create symlinks of RHSM certs path like `prod-certs/VERSION_MAJOR -> prod-certs/VERSION_MAJOR.VERSION_MINOR`
- Exclude CentOS packages public GPG keys
- Correct the list of leapp and leapp-repository rpms, that should be preserved during the 9to10 upgrade
- Exclude **Microsoft** Vendor from all upgrade paths
- Add **EPEL**, **Docker CE** and **PostgreSQL** Vendors for 9to10 upgrade path

## 2025-01-23

Released from Testing to Stable:

#### Leapp code enhancements

- Synced leapp code 0.21 with upstream’s [latest pre-0.22 state (518722058ca53e94c8efa8958ca8fd7cac40dca7)](https://github.com/oamg/leapp-repository/commit/518722058ca53e94c8efa8958ca8fd7cac40dca7) (version 0.21.0-5).
- Fix pes events scanner crashing when there are duplicate packages in the received instructions.
- Fix pes events scanner not respecting user’s transaction configuration.
- Fix storage scanner crashing when command outputs contain colon character.
- Activate LVM VGs with `--sysinit` option to correct the use in the upgrade initramfs.
- Minor improvements in preupgrade reports.
- Resolves: RHEL-67621, RHEL-34570, RHEL-44596, RHEL-50076.

## 2025-01-08

Released from Testing to Stable:

#### General updates

- Leapp data updated to [the latest upstream state (2dc7efa41ccf7206e0e33d687d7931846f3e4390)](https://github.com/oamg/leapp-repository/commit/2dc7efa41ccf7206e0e33d687d7931846f3e4390) with an extended hardware support list from AlmaLinux OS 9.5.
- Leapp version updated to `0.21.0-4.elevate.4`.

#### PES data updates

- `pes-events.json` updated to the latest upstream state.
- `config.json` updates:
  - Add new repository replacements for RHEL10-HighAvailability and RHEL10-SAP-Solutions (except for Oracle Linux).
  - Add RHEL9-Supplementary to the removable repositories list for all supported OSes.
  - Add RHEL10-HighAvailability and RHEL10-SAP-Solutions to the removable repositories list for Oracle Linux.
  - Add RedHat cloud-client-configuration to the removable packages for all supported upgrade scenarios.
- `epel_pes.json_template` cleanup: fixed duplicated `ids` and `set_ids`.
- `pes_events_build_date` package updated version and release: `0.5-1.20241127`.

#### Leapp code enhancements

- Leapp code updated to [the latest upstream state (3c3421a0f155fe3bdfaee74c5345e86874684a09)](https://github.com/oamg/leapp-repository/commit/3c3421a0f155fe3bdfaee74c5345e86874684a09).
- Introduce the upgrade path from EL 8.10 to EL 9.6.
- Require leapp-framework 6.0+ and updated dependency packages.
- Address a number of RHEL bug reports RHEL-23473, RHEL-67621, RHEL-57064, RHEL-56251, RHEL-50686, RHEL-41193, RHEL-34570, RHEL-26459, RHEL-23473, RHEL-16881, RHEL-3294.
- Enable `net.naming-scheme` by default.
- Enable upgrade for systems with LUKS bound to Clevis with TPM 2.0 token.
- Capped sparse file sizes to 1TiB for storage optimization.
- Adjust resource limitations for leapp to be able to perform the upgrade.
- Fix problems with the bootloader when upgrading to EL 9.6 on ARM.
- Fix the report when handling broken parsing of kernel cmdline.
- Handle default kernel cmdline when multiple boot entries for the default kernel are defined.
- Generate proper error message instead of ModelViolationError when parsing invalid repository definition.
- Skip checking of (PKI) `directory-hash` dir to speed up the upgrade process and clean logs.
- Update leapp upgrade data files.

#### Vendor-Specific Changes

- Introduce 2 new actors add_arm_bootloader_workaround, remove_upgrade_efi_entry use specific to particular OS, EFI directory location path, like `/boot/efi/EFI/$distro_dir`.
- Remove `0006-ReadOfKernelArgsError-fix-the-error.patch` that has been incorporated upstream.
- Add the `9.6` version as supported for all supported operating systems.
- Remove the `9.6` version from the upgrade path for all supported operating systems until this version is released.
- Add PostgreSQL support for ARM architecture (signature: `6c7cb6ef305d49d6`).

## 2024-12-10

- Support for EuroLinux has been discontinued due to its [end-of-life as a Linux distribution in 23 October 2024](https://docs.euro-linux.com/).

## 2024-11-18

Released from Testing to Stable:

- Update AlmaLinux leapp upgrade repository files to use `$releasever` instead of major OS version (e.g., `8` or `9`).
- Add CentOS 7 ELS repos support for upgrades to Oracle Linux 8.
- Add KernelCare vendor support for EL8 to EL9 upgrades.
- Add support for architectures other than x86_64 by updating map files. Users can follow the standard [Quickstart guide](/elevate/ELevate-quickstart-guide) without any additional steps for these architectures.
- Avoid creating symbolic links such as `/etc/leapp/repos.d/system_upgrade;67377d17` and prevent conflicts between `leapp-upgrade-*` and `leapp-data-*` packages in the `/etc/leapp/repos.d/system_upgrade` path when upgrading CentOS 7 to AlmaLinux OS 9. These issues occur if `leapp-data-*` packages remain installed after upgrading from CentOS 7 to EL8. Therefore, **we strongly recommend removing all ELevate-related EL7 packages before proceeding with the upgrade to EL9**.

## 2024-10-18

Released from Testing to Stable:

- Extend upgrade path with the ability to elevate to AlmaLinux OS 8 versions _8.7_, _8.8_, _8.9_, _8.10_, and AlmaLinux OS 9 versions _9.0_, _9.1_, _9.2_, _9.3_, _9.4_ versions with --target option set.
- Remove the _9.5_ target version from the upgrade path for all supported operating systems until this version is released.

## 2024-10-09

Released from Testing to Stable:

- Fixed leapp actions that were causing packages removal and as so the upgrade process to fail:
  - For configurations with **Imunify360** repository enabled, a _replace_ leapp action will be taken for the `libunwind` package.
  - For configurations with **EPEL** repository enabled, a _move_ leapp action will be taken for the `GeoIP` package.
  - For other configurations, these packages will be removed during the upgrade process.
- Added **CloudLinux Imunify360 alt-php** 3rd party repository support for EL7 to EL8 upgrades for all supported systems.
  - Before the upgrade, you must replace the `<imunify360_alt-php_token>` string in the `/etc/yum.repos.d/imunify360-alt-php.repo` config with the token from the `/etc/leapp/files/vendors.d/imunify360-alt-php.repo`.
- Unnecessery `openssl-libs` package split was removed for EL8 to EL9 upgrades for all supported systems.

## 2024-09-24

Released from Testing to Stable:

- Added **Microsoft Linux Package Repositories** support for all supported operating systems.
- Added **Docker CE** support for all supported operating systems.
- leapp-repository rebased to upstream version [**0.21.0**](https://github.com/oamg/leapp-repository/releases/tag/v0.21.0).
- leapp rebased to upstream version [**0.18.0**](https://github.com/oamg/leapp/releases/tag/v0.18.0).
- leapp-data:
  - Switch CentOS Stream9 repositories from mirrorlist into baseurl at [mirror.stream.centos.org](https://mirror.stream.centos.org/).

## Get Help

For more help and assistance reach out to us in the ~migration channel on the [AlmaLinux Community Chat](https://chat.almalinux.org/almalinux/channels/migration).
