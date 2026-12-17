---
title: "User Guide: AlmaLinux *Software Bill of Materials (SBOM)*"
---

# AlmaLinux SBOM User Guide

## About _SBOM_

_SBOM (Software Bill of Materials)_ is a list of all open-source and third-party components used in a codebase, along with their licensing information, version numbers, and any known vulnerabilities.

[AlmaLinux Build System](https://github.com/AlmaLinux/build-system) has implemented _SBOM_ into its pipeline for security purposes, such as tracing the build process, ensuring that only trusted sources are used, and reducing the risk of data corruption.

## About immudb

The AlmaLinux SBOM data is stored in Codenotary's [immudb](https://docs.immudb.io/master/immudb.html#what-is-immudb), which ensures data integrity and provides a chain of trust and traceability. Each stage of the build process goes through authentication and notarization.

AlmaLinux OS Team has developed [alma-sbom](https://github.com/AlmaLinux/alma-sbom), the SBOM data management utility for AlmaLinux, that generates SBOM records and allows users to track a package to verify if it is notarized and trusted.

## Requirements

To use the SBOM tool, you need:

- A Linux host with RPM's Python bindings (`python3-rpm`). AlmaLinux installs them by default; on other distributions, install `python3-rpm` first. Every subcommand uses them, and the `iso` subcommand also relies on Linux-only features (`memfd_create`, `/proc`), so macOS and Windows are not supported.
- Python 3.9 or newer.
- `git`, since alma-sbom and its `immudb-wrapper` dependency are installed from GitHub.
- An internet connection to reach the AlmaLinux Build System and the AlmaLinux immudb instance.

Inside a virtual environment, the `rpm` shim package is installed automatically and loads the system bindings.

## Get the AlmaLinux SBOM tool

### Option 1: pipx (recommended)

[pipx](https://pipx.pypa.io/stable/) is a tool to install and run Python applications in isolated environments. The `pipx` package is released in [Fedora EPEL](https://docs.fedoraproject.org/en-US/epel/), so on AlmaLinux you can install it with:

```
dnf install epel-release
dnf install pipx
```

Then install alma-sbom directly from GitHub:

```
pipx install git+https://github.com/AlmaLinux/alma-sbom.git
```

Or, if you have already cloned the [alma-sbom](https://github.com/AlmaLinux/alma-sbom) repository, run `pipx install .` inside the cloned repository.

### Option 2: Python virtual environment

- Clone the [alma-sbom](https://github.com/AlmaLinux/alma-sbom) repository and navigate to the _alma-sbom_ directory:

  ```
  git clone https://github.com/AlmaLinux/alma-sbom.git
  cd alma-sbom
  ```

- Create a Python virtual environment:

  ```
  python3 -m venv env
  ```

- Activate the virtual environment:

  ```
  source env/bin/activate
  ```

- Install alma-sbom and its dependencies:

  ```
  pip install .
  ```

Either way, you get the `alma-sbom` command. Run `alma-sbom --help` to check the installation, and `alma-sbom <subcommand> --help` for the options of a subcommand. Among the installed dependencies there is [immudb-wrapper](https://github.com/AlmaLinux/immudb-wrapper), which is used to interact with the immudb database to save or get SBOM information based on the RPM package hash. By default, the tool uses the public read-only credentials and the AlmaLinux immudb instance provided by that module, so normally you do not need to configure any immudb credentials.

### Get the package you want to inspect

To inspect a desired package for _SBOM_ information, you need the package information that can be found in the [AlmaLinux Build System](https://build.almalinux.org/). You can use the package _build-id_ or its _rpm-package-hash_.

- Navigate to the [AlmaLinux Build System](https://build.almalinux.org/).
- Find the package you want to inspect in the **Feed** or by using the **Search**.
- Click **Details**.
  ![image](/images/sbom-details.webp)
- Now you can see the **build-id** and the package's **rpm-package-hash**. The cryptographic hash ensures the integrity of this SBOM, meaning it hasn't been tampered with since being stored in immudb.
  You can see and copy the hash by hovering the mouse on the _key_ sign and by clicking it.
  ![image](/images/sbom-details2.webp)

If you have the RPM file locally, you can compute its hash yourself instead — the hash is the SHA-256 checksum of the `.rpm` file:

```
sha256sum package.rpm | cut -d' ' -f1
```

Or you can use the `.rpm` file itself without computing the hash, by passing it to `alma-sbom package` with the `--rpm-package` option.

## Using the AlmaLinux SBOM tool

The command takes the following form:

```
alma-sbom [global options] {build,package,iso} [subcommand options]
```

There are three subcommands, one for each kind of artifact:

| Subcommand | SBOM for                                             | Required input                          |
| ---------- | ---------------------------------------------------- | --------------------------------------- |
| `build`    | A build, with every package it produced              | `--build-id`                            |
| `package`  | A single RPM package                                 | `--rpm-package-hash` or `--rpm-package` |
| `iso`      | An installer ISO image, with every RPM package on it | `--iso-image`                           |

:::warning
Global options must be given **before** the subcommand. For example, `alma-sbom --file-format cyclonedx-json build --build-id 4372` works, but `alma-sbom build --build-id 4372 --file-format cyclonedx-json` fails with `unrecognized arguments`.
:::

### Global options

- `--output-file` — the file you want to save the generated SBOM to. If not provided, the resulting SBOM is printed to stdout.
- `--file-format` — the SBOM standard and file format you want to generate. The default is `spdx-json`. Supported combinations:

  | SBOM standard | Values                                                            |
  | ------------- | ----------------------------------------------------------------- |
  | SPDX 2.3      | `spdx-json`, `spdx-xml`, `spdx-yaml`, `spdx-tagvalue`, `spdx-rdf` |
  | CycloneDX 1.6 | `cyclonedx-json`, `cyclonedx-xml`                                 |

- `--albs-url` — the URL of the AlmaLinux Build System, if different from the production one, _https://build.almalinux.org_.
- `--immudb-username`, `--immudb-password`, `--immudb-database`, `--immudb-address` — connection settings for immudb. They can also be set with the `IMMUDB_USERNAME`, `IMMUDB_PASSWORD`, `IMMUDB_DATABASE` and `IMMUDB_ADDRESS` environment variables. By default, the public read-only credentials and the AlmaLinux immudb instance from the immudb-wrapper module are used, so you normally don't need to set them.
- `--immudb-public-key-file` — (optional) path of the public key to use for authenticating requests. Can also be set with the `IMMUDB_PUBLIC_KEY_FILE` environment variable.
- `--verbose` or `--debug` — print verbose or debug output.

### Creating an SBOM of a build

You can get the SBOM of a build using the `build` subcommand, providing the **build-id** — the ID of the build in the AlmaLinux Build System, as shown in the build URL, e.g. `https://build.almalinux.org/build/4372`.

Here is the command example of generating an SBOM record using the build ID option:

```bash
alma-sbom --output-file 17812.json --file-format cyclonedx-json build --build-id 17812
```

:::warning
The `build` subcommand is currently broken against the production AlmaLinux Build System: `albs.py` reads the build owner's `email` field, which the production ALBS API no longer returns, so the command fails with `KeyError: 'email'`. This is tracked in [AlmaLinux/alma-sbom#94](https://github.com/AlmaLinux/alma-sbom/issues/94). Until it is fixed, use the `package` subcommand with `--rpm-package-hash` or `--rpm-package` to get SBOMs for the individual packages of the build.
:::

### Creating an SBOM of a package

You can get the SBOM of a package using the `package` subcommand, providing exactly one of the following arguments:

- `--rpm-package-hash` — the immudb hash of the package. This is the SHA-256 checksum of the `.rpm` file, so you can get it from the build details page in the AlmaLinux Build System or with `sha256sum package.rpm | cut -d' ' -f1`.
- `--rpm-package` — the path to a local RPM package file.

When using `--rpm-package`, the package file's hash is looked up in immudb and the result is merged with the metadata from the RPM header. If the package is not found in immudb (for example, it was not built by the AlmaLinux Build System), a warning is printed and the SBOM is generated from the RPM header only.

The command example with the immudb hash of the package:

```bash
alma-sbom --output-file package.json --file-format cyclonedx-json package --rpm-package-hash 05dc1b806bd5456d40e3d7f882ead037aaf480c596e83fbfb6ab86be74a2d8d1
```

An example of generating an SBOM from a local RPM file, in SPDX YAML format with debug output:

```bash
alma-sbom --debug --file-format spdx-yaml package --rpm-package /path/to/package.rpm
```

#### An example output of CycloneDX format:

The following is a trimmed excerpt of the CycloneDX output generated for the `bash-5.1.8-9.el9` package (alma-sbom 0.0.2, CycloneDX 1.6):

:::details

```json
{
  "metadata": {
    "component": {
      "bom-ref": "BomRef.9461618507819548.46504633376574067",
      "cpe": "cpe:2.3:a:almalinux:bash:5.1.8-9.el9:*:*:*:*:*:*:*",
      "hashes": [
        {
          "alg": "SHA-256",
          "content": "05dc1b806bd5456d40e3d7f882ead037aaf480c596e83fbfb6ab86be74a2d8d1"
        }
      ],
      "name": "bash",
      "publisher": "AlmaLinux OS Foundation",
      "purl": "pkg:rpm/almalinux/bash@5.1.8-9.el9?arch=x86_64&distro=almalinux-9&upstream=bash-5.1.8-9.el9.src.rpm",
      "type": "library",
      "version": "0:5.1.8-9.el9"
    }
  },
  "serialNumber": "urn:uuid:86c4a2b3-5cb5-4c37-840f-a1758bfee238",
  "version": 1,
  "$schema": "http://cyclonedx.org/schema/bom-1.6.schema.json",
  "bomFormat": "CycloneDX",
  "specVersion": "1.6"
}
```

:::

#### An example output of SPDX format:

The following is a trimmed excerpt of the SPDX output generated for the same package (alma-sbom 0.0.2, SPDX 2.3). Note that the `documentNamespace` line shows a known bug of alma-sbom 0.0.2 — the UUID is rendered as a Python tuple repr instead of a plain UUID string ([AlmaLinux/alma-sbom#95](https://github.com/AlmaLinux/alma-sbom/issues/95)); the expected form is `https://security.almalinux.org/spdx-0:bash-5.1.8-9.el9-1955a864-dad6-406e-b8f2-f12ce800e16d`.

:::details

```json
{
  "SPDXID": "SPDXRef-DOCUMENT",
  "creationInfo": {
    "created": "2026-12-15T02:11:12Z",
    "creators": [
      "Organization: AlmaLinux OS Foundation",
      "Tool: AlmaLinux Build System 0.1",
      "Tool: alma-sbom 0.0.2",
      "Tool: Immudb Wrapper 0.1.2",
      "Tool: spdx-tools 0.8"
    ]
  },
  "dataLicense": "CC0-1.0",
  "name": "0:bash-5.1.8-9.el9",
  "spdxVersion": "SPDX-2.3",
  "documentNamespace": "https://security.almalinux.org/spdx-0:bash-5.1.8-9.el9-(UUID('1955a864-dad6-406e-b8f2-f12ce800e16d'),)",
  "packages": [
    {
      "SPDXID": "SPDXRef-0",
      "downloadLocation": "NOASSERTION",
      "filesAnalyzed": false,
      "name": "bash",
      "supplier": "Organization: AlmaLinux OS Foundation",
      "versionInfo": "0:5.1.8-9.el9"
    }
  ]
}
```

:::

### Creating an SBOM of an ISO image

You can get the SBOM of an ISO image using the `iso` subcommand, providing the `--iso-image` argument — the path to the AlmaLinux DVD or Minimal installer ISO image you want to generate the SBOM for. Boot images aren't supported, since they don't contain packages, and ISO images of other distributions are rejected.

Every RPM package on the image is read and, like with `--rpm-package`, enriched with immudb data when available. Large images such as the DVD contain thousands of packages, so this can take a while; use `--debug` to see progress.

```bash
alma-sbom --output-file iso.spdx.json iso --iso-image /path/to/isoimage
```

## Troubleshooting

- `Error opening RPM package: public key not available` with `package --rpm-package` or `iso`: the system `rpm` library verifies package signatures and the AlmaLinux GPG key for that package's major version isn't imported. This can happen on non-AlmaLinux hosts or when checking packages from a different major version than the host. Import the matching key:

  ```
  sudo rpm --import https://repo.almalinux.org/almalinux/RPM-GPG-KEY-AlmaLinux-<major version>
  ```

  using `8`, `9` or `10` for the major version, or compute the hash with `sha256sum package.rpm | cut -d' ' -f1` and use `--rpm-package-hash` instead.

- `Failed to get data from immudb for hash value: ...` with `--rpm-package-hash`: the hash is not a notarized package hash. Make sure you are using the 64-character SHA-256 hash of the package, not a git commit hash.

## Contribute

If you have a question, want to file a bug, please, create an [issue](https://github.com/AlmaLinux/alma-sbom/issues) and reach out to us through the [SIG/Build System](https://chat.almalinux.org/almalinux/channels/build-system) chat channel.

Interested in contributing to the project?

- Fork the [repository](https://github.com/AlmaLinux/alma-sbom).
- Create a new feature branch.
- Write your change.
- Submit a pull request.
- The SIG members will appreciate and review your contribution!

To run the tests, install the development dependencies and run the test suite:

```
pip install -e .[dev]
pytest tests/pytest/
```
