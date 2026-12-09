---
title: "Generic Cloud (Cloud-init)"
---

# AlmaLinux OS Generic Cloud (Cloud-init) image

The Generic Cloud image is a general purpose virtual machine image that
contains the [Cloud-init](https://cloud-init.io/) package. During boot,
cloud-init will take configuration options from cloud metadata and
initialize a system accordingly. This may include network
configuration, user's SSH key pair installation, attaching storage devices, etc.

## Download images

The AlmaLinux OS Generic Cloud image is available from our
[mirrors](https://mirrors.almalinux.org/) and from the main AlmaLinux OS
repositories:

|                 |                                                                              |                                                                         |                                                                          |                                                                          |                                                                      |
| --------------- | ---------------------------------------------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------ | ------------------------------------------------------------------------ | -------------------------------------------------------------------- |
| AlmaLinux OS 8  | [x86_64](https://repo.almalinux.org/almalinux/8/cloud/x86_64/images/)        | [aarch64](https://repo.almalinux.org/almalinux/8/cloud/aarch64/images)  | [ppc64le](https://repo.almalinux.org/almalinux/8/cloud/ppc64le/images/)  | [s390x](https://repo.almalinux.org/almalinux/8/cloud/s390x/images/)      |                                                                      |
| AlmaLinux OS 9  | [x86_64](https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/)        | [aarch64](https://repo.almalinux.org/almalinux/9/cloud/aarch64/images/) | [ppc64le](https://repo.almalinux.org/almalinux/9/cloud/ppc64le/images/)  | [s390x](https://repo.almalinux.org/almalinux/9/cloud/s390x/images/)      |                                                                      |
| AlmaLinux OS 10 | [x86_64_v2](https://repo.almalinux.org/almalinux/10/cloud/x86_64_v2/images/) | [x86_64](https://repo.almalinux.org/almalinux/10/cloud/x86_64/images/)  | [aarch64](https://repo.almalinux.org/almalinux/10/cloud/aarch64/images/) | [ppc64le](https://repo.almalinux.org/almalinux/10/cloud/ppc64le/images/) | [s390x](https://repo.almalinux.org/almalinux/10/cloud/s390x/images/) |

## Use the image on OpenStack

Upload the image to the Image service and start an instance with your key pair:

```shell
$ openstack image create --disk-format qcow2 --container-format bare \
    --file AlmaLinux-10-GenericCloud-latest.x86_64.qcow2 almalinux-10
$ openstack server create --image almalinux-10 --flavor <flavor> \
    --key-name <key pair> --network <network> <instance name>
```

Cloud-init creates the `almalinux` user and installs the public key of the
key pair for it. Log in as `almalinux`; the user can run `sudo` without a
password. Password logins are disabled.

### ppc64le and s390x instances need a config drive

Before it runs, cloud-init checks whether the instance is on a cloud it
knows. It recognizes OpenStack by the DMI (SMBIOS) data of the virtual
machine, or by an attached config drive. IBM POWER (ppc64le) and IBM Z
(s390x) virtual machines have no DMI data, so on these architectures an
instance without a config drive is not recognized and cloud-init stays
disabled: the `almalinux` user is not created, the SSH key is not installed,
and SSH asks for a password that does not exist.

This is deliberate in cloud-init, not a defect of the image. An instance
that cannot prove which cloud it runs on must not fetch its configuration
from the metadata service address, because anything on the local network
could answer there (CVE-2024-6174). See
[Strict datasource identity before network](https://docs.cloud-init.io/en/latest/reference/breaking_changes.html)
in the cloud-init documentation.

Start such instances with a config drive:

```shell
$ openstack server create --config-drive True --image almalinux-10-ppc64le \
    --flavor <flavor> --key-name <key pair> --network <network> <instance name>
```

or make it the default for every instance started from the image:

```shell
$ openstack image set --property img_config_drive=mandatory almalinux-10-ppc64le
```

If your network is trusted and you prefer the metadata service to a config
drive, you can tell cloud-init in your own copy of the image that it runs on
OpenStack. Either add a file such as `/etc/cloud/cloud.cfg.d/99-datasource.cfg`
with

```yaml
datasource_list: [OpenStack]
```

or add `ci.ds=OpenStack` to the kernel command line.

To check on a running instance which data source was found, look at
`/run/cloud-init/ds-identify.log` and the output of `cloud-init status --long`.

## Verify AlmaLinux 8 images

### Import the AlmaLinux OS PGP public key

In order to verify a downloaded image you need to import the AlmaLinux OS PGP
public key first.

:::tip
If you are using an AlmaLinux OS-powered system, you may skip the command
below because you already have the key stored in the `/etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux` file.
Run the following command instead to import the key:

```shell
gpg --import /etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux
```

:::

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/RPM-GPG-KEY-AlmaLinux
```

Print the key fingerprint:

```shell
$ gpg --with-subkey-fingerprints RPM-GPG-KEY-AlmaLinux
gpg: WARNING: no command supplied.  Trying to guess what you mean ...
pub   rsa4096 2021-01-12 [C] [expires: 2024-01-12]
      5E9B8F5617B5066CE92057C3488FCF7C3ABB34F8
uid           AlmaLinux <packager@almalinux.org>
sub   rsa3072 2021-01-12 [S] [expires: 2024-01-12]
```

The fingerprint is `5E9B8F5617B5066CE92057C3488FCF7C3ABB34F8`. If you see a
different fingerprint, it means you downloaded a compromised file. Please,
[let us know](mailto:security@almalinux.org) a mirror from which you
downloaded the file, remove the file and retry the download from another
mirror.

Next you need to import the key:

```shell
$ gpg --import RPM-GPG-KEY-AlmaLinux
gpg: key 488FCF7C3ABB34F8: public key "AlmaLinux <packager@almalinux.org>" imported
gpg: Total number processed: 1
gpg:               imported: 1
```

### Download and verify the image

Download checksum file and its signature first:

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/8/cloud/x86_64/images/CHECKSUM
$ curl -O -s https://repo.almalinux.org/almalinux/8/cloud/x86_64/images/CHECKSUM.asc
```

Verify the checksum file signature:

```shell
$ gpg --verify CHECKSUM.asc CHECKSUM
gpg: Signature made Sat 12 Nov 00:13:38 CET
gpg:                using RSA key E53CF5EF91CEB0AD1812ECB851D6647EC21AD6EA
gpg: Good signature from "AlmaLinux <packager@almalinux.org>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: 5E9B 8F56 17B5 066C E920  57C3 488F CF7C 3ABB 34F8
     Subkey fingerprint: E53C F5EF 91CE B0AD 1812  ECB8 51D6 647E C21A D6EA
```

Make sure that you see the `Good signature from "AlmaLinux <packager@almalinux.org>"`
message in the output.

Download the latest image version:

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/8/cloud/x86_64/images/AlmaLinux-8-GenericCloud-latest.x86_64.qcow2
```

and verify its checksum:

```shell
$ sha256sum -c CHECKSUM 2>&1 | grep OK
AlmaLinux-8-GenericCloud-latest.x86_64.qcow2: OK
```

If the output is different, you should download the image again. Trying another
mirror may be a good idea.

## Verify AlmaLinux 9 images

### Import the AlmaLinux OS PGP public key

In order to verify a downloaded image you need to import the AlmaLinux OS PGP
public key first.

:::tip
If you are using an AlmaLinux OS-powered system, you may skip the command
below because you already have the key stored in the `/etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux-9` file.
Run the following command instead to import the key:

```shell
gpg --import /etc/pki/rpm-gpg/RPM-GPG-KEY-AlmaLinux-9
```

:::

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/RPM-GPG-KEY-AlmaLinux-9
```

Print the key fingerprint:

```shell
$ gpg --with-subkey-fingerprints RPM-GPG-KEY-AlmaLinux-9
pub   rsa4096 2022-01-18 [SC]
      BF18AC2876178908D6E71267D36CB86CB86B3716
uid           AlmaLinux OS 9 <packager@almalinux.org>
sub   rsa4096 2022-01-18 [E]
```

The fingerprint is `BF18AC2876178908D6E71267D36CB86CB86B3716`. If you see a
different fingerprint, it means you downloaded a compromised file. Please,
[let us know](mailto:security@almalinux.org) a mirror from which you
downloaded the file, remove the file and retry the download from another
mirror.

Next you need to import the key:

```shell
$ gpg --import RPM-GPG-KEY-AlmaLinux-9
gpg: key D36CB86CB86B3716: public key "AlmaLinux <packager@almalinux.org>" imported
gpg: Total number processed: 1
gpg:               imported: 1
```

### Download and verify the AlmaLinux 9 image

Download checksum file and its signature first:

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/CHECKSUM
$ curl -O -s https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/CHECKSUM.asc
```

Verify the checksum file signature:

```shell
$ gpg --verify CHECKSUM.asc CHECKSUM
gpg: Signature made Fri 18 Nov 2022 04:19:01 AM CET
gpg:                using RSA key BF18AC2876178908D6E71267D36CB86CB86B3716
gpg: Good signature from "AlmaLinux OS 9 <packager@almalinux.org>" [unknown]
gpg: WARNING: This key is not certified with a trusted signature!
gpg:          There is no indication that the signature belongs to the owner.
Primary key fingerprint: BF18 AC28 7617 8908 D6E7  1267 D36C B86C B86B 3716
```

Make sure that you see the `Good signature from "AlmaLinux <packager@almalinux.org>"`
message in the output.

Download the latest image version:

```shell
$ curl -O -s https://repo.almalinux.org/almalinux/9/cloud/x86_64/images/AlmaLinux-9-GenericCloud-latest.x86_64.qcow2
```

and verify its checksum:

```shell
$ sha256sum -c CHECKSUM 2>&1 | grep OK
AlmaLinux-9-GenericCloud-latest.x86_64.qcow2: OK
```

If the output is different, you should download the image again. Trying another
mirror may be a good idea.
