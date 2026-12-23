---
title: AlmaLinux 10 OpenSCAP Guide
---

# AlmaLinux 10 OpenSCAP Guide

This guide was developed for AlmaLinux OS 10. It shows how to check a system's configuration against a security profile and how to audit installed security updates with OVAL definitions.

You can find general information about OpenSCAP in the [About OpenSCAP](/documentation/openscap-guide.md#about-openscap) section of the AlmaLinux 8 guide.

## Installing the SCAP packages

The SCAP packages are available in the AlmaLinux 10 AppStream repository:

| Package             | Description                                                                                                              |
| ------------------- | ------------------------------------------------------------------------------------------------------------------------ |
| openscap            | Provides the OpenSCAP libraries used by the other SCAP packages.                                                         |
| openscap-utils      | Includes additional command-line tools that use the OpenSCAP library.                                                    |
| openscap-scanner    | Provides the `oscap` command-line tool for evaluating systems and generating reports; required by `scap-security-guide`. |
| scap-security-guide | Contains SCAP content with security profiles based on government and industry requirements.                              |

Install the packages with:

```
sudo dnf install openscap openscap-utils scap-security-guide
```

After installation, the SCAP Security Guide content is in the _/usr/share/xml/scap/ssg/content/_ directory. The AlmaLinux 10 source data stream is named `ssg-almalinux10-ds.xml`.

## Validate Data Stream File

A source data stream file includes XCCDF content. Run the following command to validate it against its schema:

```
oscap ds sds-validate /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml && echo "ok" || echo "exit code = $? not ok"
```

The command prints _ok_ when the data stream is valid.

## Displaying information, using `oscap`

The `oscap -V` command displays information such as the specifications supported by the installed version, where schema and CPE files are stored, built-in CPE names, and the supported OVAL objects and probes.

For example:

```
OpenSCAP command line tool (oscap) 1.4.6
Copyright 2009--2023 Red Hat Inc., Durham, North Carolina.

==== Supported specifications ====
SCAP Version: 1.3
XCCDF Version: 1.2
OVAL Version: 5.11.3
CPE Version: 2.3
Asset Identification Version: 1.1
Asset Reporting Format Version: 1.1

==== Capabilities added by auto-loaded plugins ====
No plugins have been auto-loaded...

==== Paths ====
Schema files: /usr/share/openscap/schemas
Default CPE files: /usr/share/openscap/cpe

==== Inbuilt CPE names ====
AlmaLinux 8 - cpe:/o:almalinux:almalinux:8
AlmaLinux 9 - cpe:/o:almalinux:almalinux:9
AlmaLinux 10 - cpe:/o:almalinux:almalinux:10
...
```

The version numbers reflect the packages installed on the system and change with updates.

## Displaying Available Profiles

A profile is a set of security recommendations for a system. Use the `oscap info` command to list the profiles available in the SCAP Security Guide:

```
oscap info /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml
```

An example of the output:

```
Document type: Source Data Stream
Imported: 2026-11-17T05:30:00

Stream: scap_org.open-scap_datastream_from_xccdf_ssg-almalinux10-xccdf.xml
Generated: 2026-11-17T00:00:00
Version: 1.3
Checklists:
	Ref-Id: scap_org.open-scap_cref_ssg-almalinux10-xccdf.xml
		Status: draft
		Generated: 2026-11-17
		Resolved: true
		Profiles:
			Title: ANSSI-BP-028 (enhanced)
				Id: xccdf_org.ssgproject.content_profile_anssi_bp28_enhanced
			Title: ANSSI-BP-028 (high)
				Id: xccdf_org.ssgproject.content_profile_anssi_bp28_high
			Title: ANSSI-BP-028 (intermediary)
				Id: xccdf_org.ssgproject.content_profile_anssi_bp28_intermediary
			Title: ANSSI-BP-028 (minimal)
				Id: xccdf_org.ssgproject.content_profile_anssi_bp28_minimal
			Title: BSI SYS.1.1 and SYS.1.3
				Id: xccdf_org.ssgproject.content_profile_bsi
			Title: CIS AlmaLinux OS 10 Benchmark for Level 2 - Server
				Id: xccdf_org.ssgproject.content_profile_cis
			Title: CIS AlmaLinux OS 10 Benchmark for Level 1 - Server
				Id: xccdf_org.ssgproject.content_profile_cis_server_l1
			Title: CIS AlmaLinux OS 10 Benchmark for Level 1 - Workstation
				Id: xccdf_org.ssgproject.content_profile_cis_workstation_l1
			Title: CIS AlmaLinux OS 10 Benchmark for Level 2 - Workstation
				Id: xccdf_org.ssgproject.content_profile_cis_workstation_l2
			Title: Australian Cyber Security Centre (ACSC) Essential Eight
				Id: xccdf_org.ssgproject.content_profile_e8
			Title: Health Insurance Portability and Accountability Act (HIPAA)
				Id: xccdf_org.ssgproject.content_profile_hipaa
			Title: Australian Cyber Security Centre (ACSC) ISM Official - Base
				Id: xccdf_org.ssgproject.content_profile_ism_o
			Title: Australian Cyber Security Centre (ACSC) ISM Official - Secret
				Id: xccdf_org.ssgproject.content_profile_ism_o_secret
			Title: Australian Cyber Security Centre (ACSC) ISM Official - Top Secret
				Id: xccdf_org.ssgproject.content_profile_ism_o_top_secret
			Title: PCI-DSS v4.0.1 Control Baseline for AlmaLinux OS 10
				Id: xccdf_org.ssgproject.content_profile_pci-dss
			Title: DISA STIG for AlmaLinux OS 10
				Id: xccdf_org.ssgproject.content_profile_stig
			Title: DISA STIG with GUI for AlmaLinux OS 10
				Id: xccdf_org.ssgproject.content_profile_stig_gui
		Referenced check files:
			ssg-almalinux10-oval.xml
				system: http://oval.mitre.org/XMLSchema/oval-definitions-5
			ssg-almalinux10-ocil.xml
				system: http://scap.nist.gov/schema/ocil/2
```

The import and generation dates depend on the installed `scap-security-guide` version. The list of profiles also changes between releases of the package.

## View information about a profile

The `--profile` option displays information about a single profile. For example:

```
oscap info --profile xccdf_org.ssgproject.content_profile_hipaa /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml
```

An example of the output:

```
Document type: Source Data Stream
Imported: 2026-11-17T05:30:00

Stream: scap_org.open-scap_datastream_from_xccdf_ssg-almalinux10-xccdf.xml
Generated: 2026-11-17T00:00:00
Version: 1.3
Profile
	Title: Health Insurance Portability and Accountability Act (HIPAA)
	Id: xccdf_org.ssgproject.content_profile_hipaa

	Description: The HIPAA Security Rule establishes U.S. national standards ... This profile configures AlmaLinux OS 10 to the HIPAA Security Rule identified for securing of electronic protected health information. ...
```

## Scanning the system

The `oscap xccdf eval` command scans the local system against an XCCDF profile. It prints the results to the terminal and can save them to an XML results file and an HTML report. Create a directory for the reports first:

```
mkdir -p ~/report
```

Then run a scan against the HIPAA profile:

```
sudo oscap xccdf eval --profile hipaa \
  --results /tmp/ssg-results.xml \
  --report ~/report/ssg-results.html \
  /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml
```

An example of the output:

```
--- Starting Evaluation ---

Title	Verify File Hashes with RPM
Rule	xccdf_org.ssgproject.content_rule_rpm_verify_hashes
Result	pass
...
Title	Distribute the SSH Server configuration to multiple files in a config directory.
Rule	xccdf_org.ssgproject.content_rule_sshd_use_directory_configuration
Result	fail
```

A failed rule means that the system does not currently comply with that rule and may need to be reconfigured. Open `~/report/ssg-results.html` in a browser to review the full report.

:::warning
`oscap xccdf eval` exits with status 2 if any checked rule fails. On a system that has not been hardened this is expected; check the results file and the HTML report for the failing rules.
:::

:::tip
Unlike the AlmaLinux 9 data stream, the AlmaLinux 10 data stream does not reference a remote OVAL file. The `--fetch-remote-resources` option is therefore not needed for these profile scans. It is needed only when the SCAP content itself refers to remote resources.
:::

## Generating a Full Security Guide

To create a full security guide for a system based on an XCCDF profile, use the `oscap xccdf generate guide` command:

```
sudo oscap xccdf generate guide --profile hipaa \
  /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml > ~/report/security_guide.html
```

The guide lists security-relevant configuration settings and often includes example Bash remediation scripts and Ansible snippets. Test any remediation on a non-production system first, because applying it can change how the system behaves.

:::tip
Run the `oscap info /tmp/ssg-results.xml` command to review the document and profile metadata of a scan results file. To generate remediation scripts from those results, use the `oscap xccdf generate fix` command shown below with `/tmp/ssg-results.xml` instead of the data stream.
:::

## Remediating a System For Compliance With a Security Profile

Remediation is recommended after a fresh installation where no profile was selected during installation. OSCAP can apply remediation steps to rules that failed during a scan.

:::warning
Remediation does not guarantee compliance if the system configuration changes afterward. Remediation steps change system settings and cannot be automatically reverted once applied, so test them on a non-production system first.
:::

Run `oscap xccdf eval` with the `--profile` and `--remediate` options to apply remediations automatically:

```
sudo oscap xccdf eval --profile hipaa \
  --remediate /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml
```

After that, reboot the system and scan it again to validate the changes.

You can also generate a remediation script to review and modify before applying it. This command generates a script with all remediations present in a profile:

```
oscap xccdf generate fix --profile hipaa --fix-type bash \
  --output all-remediations.sh /usr/share/xml/scap/ssg/content/ssg-almalinux10-ds.xml
```

To generate a script containing only the remediations that a scan found necessary, use the XML results file instead of the data stream:

```
oscap xccdf generate fix --profile hipaa --fix-type bash \
  --output remediations.sh /tmp/ssg-results.xml
```

## Auditing for Vulnerabilities By Using OVAL Definitions

### About OVAL

The OVAL definition file is used to scan the system and verify whether applicable security updates have been installed. For information about supported AlmaLinux OS versions and their public OVAL streams, see the [AlmaLinux OVAL streams](/documentation/oval-streams.md) wiki page.

AlmaLinux 10 provides two versions of the file: `org.almalinux.alsa-10.xml` and `org.almalinux.alsa-10.xml.bz2`. They contain the same definitions; the second one is compressed.

### Getting an OVAL file

Download the file from the AlmaLinux OVAL stream with a browser or the `wget` command:

```
wget https://security.almalinux.org/oval/org.almalinux.alsa-10.xml
```

or:

```
wget https://security.almalinux.org/oval/org.almalinux.alsa-10.xml.bz2
```

:::tip
Extract the compressed file before using it:

```
bzip2 -d org.almalinux.alsa-10.xml.bz2
```

:::

### Displaying information about an OVAL file

Run the `oscap info` command to display information about an OVAL file:

```
oscap info org.almalinux.alsa-10.xml
```

An example of the output:

```
Document type: OVAL Definitions
OVAL version: 5.10
Generated: 2026-12-16T08:20:20
Imported: 2026-12-16T16:21:04
```

The dates change whenever the stream is regenerated.

### Validating an OVAL file

Run the `oscap oval validate` command to validate the file against its schema:

```
oscap oval validate org.almalinux.alsa-10.xml && echo "ok" || echo "exit code = $? not ok"
```

The command prints _ok_ if the file is valid and properly structured.

### Performing a scan

Run the following command to audit the system with the OVAL definitions:

```
sudo oscap oval eval --results /tmp/alsa-results-oval.xml \
  --report ~/report/alsa-report-oval.html org.almalinux.alsa-10.xml
```

An example of the output:

```
Definition oval:org.almalinux.alsa:def:202699720: false
...
Definition oval:org.almalinux.alsa:def:2026115622: true
...
Definition oval:org.almalinux.alsa:def:2025000003: false
Evaluation done.
```

A result of _false_ means the update has been applied. A result of _true_ means the system is vulnerable and the update has not been applied.

The HTML report can be regenerated from the results file and opened in a browser:

```
sudo oscap oval generate report /tmp/alsa-results-oval.xml ~/report/alsa-report-oval.html
```

## SCAP Workbench

SCAP Workbench provides a graphical interface for selecting profiles and scanning local or remote systems. It is not currently available from AlmaLinux 10 repositories, so use the `oscap` command-line tool described in this guide. The [AlmaLinux 9 OpenSCAP Guide](/documentation/openscap-guide-for-9.md#scap-workbench) describes the Workbench interface for systems where it is available.
