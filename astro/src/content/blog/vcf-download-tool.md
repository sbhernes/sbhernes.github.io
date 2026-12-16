---
title: "VMware Cloud Foundation 9.1 – Getting Started with VCF Download Tool"
description: "A hands-on guide to registering VCF Download Tool, exploring releases, filtering binaries and artifacts, and preparing software and metadata for an offline depot."
slug: "vcf-download-tool"
cover: "/assets/images/vcf-download-tool/cover.webp"
draft: false
publishedAt: 2026-12-16
---

When working with VMware Cloud Foundation (VCF), getting hold of the right software is often one of the first challenges. This becomes particularly important when the platform has restricted internet access, or when you want to control exactly which releases and components are made available.

The **VCF Download Tool (VCFDT)** is a command-line utility that helps with this. Instead of manually collecting installation packages and metadata, you can explore the Broadcom depot, filter the available software and download what you need.

In this post, I'll walk through the commands I find useful when getting started with the tool. The examples were tested with **VCF Download Tool 9.1.2.0 (build 25936684)** on Linux. The tool is also available for Windows.

## 1. Understanding the VCF Download Tool

There are three types of content worth understanding before we start:

| Content | What it contains |
| --- | --- |
| Binaries | Installation, upgrade and patch packages for VCF components |
| Artifacts | Workload component packages and OCI-based content, such as Kubernetes releases and Supervisor Services |
| Metadata | Release manifests, product version catalogs, compatibility data and vSAN HCL information |

The tool is particularly useful for building an offline depot. A download host with internet access retrieves the software from Broadcom, and the resulting content can then be made available to the VCF environment using the appropriate depot workflow.

VCF 9.1.1 introduced support for downloading workload artifacts, which makes the tool useful for much more than the traditional infrastructure binaries.

## 2. Getting started

You can obtain the VCF Download Tool from the [Broadcom Support Portal](https://support.broadcom.com/). Look for VCF Download Tool in the Drivers & Tools section of your VCF release, download the package and extract it on a supported system.

For the examples below, I am using an existing VCF Infrastructure Services (VIS) appliance. In this lab the executable is under `/usr/local/bin`.

Before getting started, you need:

- Access to the Broadcom Support Portal and the VCF Business Services Console.
- A valid software depot registration and activation code.
- Network connectivity from the download host to the Broadcom online depot.
- Sufficient storage for the packages, metadata and temporary files.

Navigate to the tool's directory and check the version:

```bash
cd /usr/local/bin
./vcf-download-tool --version
```

![VCF Download Tool reporting version 9.1.2.0.25936684](/assets/images/vcf-download-tool/01-version.webp)

The built-in help is a good starting point:

```bash
./vcf-download-tool --help
```

![The main VCF Download Tool command groups](/assets/images/vcf-download-tool/02-help.webp)

| Command group | Purpose |
| --- | --- |
| `binaries` | Work with VCF software packages |
| `configuration` | Generate or retrieve configuration values |
| `metadata` | Manage release and compatibility metadata |
| `releases` | Discover available VCF releases |
| `esx` | Manage ESX binaries and depots |
| `depot` | Software depot operations |
| `artifacts` | Manage workload component artifacts |

On Windows, run the commands from the extracted tool's bin directory using `.\vcf-download-tool`. PowerShell uses the backtick for line continuation instead of the Linux backslash.

## 3. Software Depot ID and activation code

With VCF 9.1, an activation code is used to authenticate software depot downloads. Unlike older guides that refer to a download token, the examples in this post use the activation-code-file option.

Start by exploring the configuration commands:

```bash
./vcf-download-tool configuration --help
```

![Configuration command help showing generate and get](/assets/images/vcf-download-tool/03-configuration-help.webp)

To see the options for generating a Software Depot ID:

```bash
./vcf-download-tool configuration generate --help
```

![Help for generating a Software Depot ID](/assets/images/vcf-download-tool/04-generate-help.webp)

For a new, unregistered installation, generate a Software Depot ID:

```bash
./vcf-download-tool configuration generate --software-depot-id
```

Register the depot using that ID in the [VCF Business Services Console](https://vcf.broadcom.com/) and generate the corresponding activation code.

**If the tool is already registered, do not regenerate its ID just to follow this guide.** The existing activation code must match the depot registration. Use the existing registration unless you intend to reconfigure authentication.

Store the activation code in a protected text file and keep it out of source control, screenshots and shell history. The examples use an existing file at `/usr/local/bin/activationcode.txt`. Your own path can be different. On the VIS appliance, the managed activation code may also be located at `/opt/vis/config/depot/activation-code`; use the file appropriate to your registration.

The following option tells the tool which activation code file to use:

```bash
--depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

The registration itself is not shown in the screenshots, and I reused an existing working registration rather than generating a new one.

## 4. Discover available VCF releases

Before choosing a version to download, you can query the available VCF releases:

```bash
./vcf-download-tool releases list \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Available VCF releases returned from the Broadcom depot](/assets/images/vcf-download-tool/09-releases.webp)

At the time of testing, the depot returned releases ranging from 4.4.1.0 to 9.1.2.0. This is a useful way to discover valid release identifiers before running a download command. The list is not a support or entitlement matrix.

## 5. Listing installation and upgrade binaries

One of the most useful features is the ability to see what is available before downloading anything substantial.

### Installation binaries

The following command lists installation packages for VCF 9.1.2:

```bash
./vcf-download-tool binaries list \
  --sku VCF \
  --vcf-version 9.1.2 \
  --type INSTALL \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Installation binaries for VCF 9.1.2, showing 24 entries](/assets/images/vcf-download-tool/05-install-binaries.webp)

My result included 24 entries, covering components such as vCenter, NSX, VCF Operations, VCF Automation and the VCF Download Tool itself.

### Upgrade binaries and patches

To explore update packages for the same release, change the type to `UPGRADE`:

```bash
./vcf-download-tool binaries list \
  --sku VCF \
  --vcf-version 9.1.2 \
  --type UPGRADE \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Upgrade query returning 22 patch packages](/assets/images/vcf-download-tool/06-upgrade-binaries.webp)

In this example the query returned 22 entries, all labelled PATCH. The output provides the component identifier, full name, version, release date and size.

The important distinction is that the list lets you inspect the packages first. It does not download the listed binaries, although the tool does retrieve the metadata needed to build the list.

## 6. Listing workload artifacts

The artifacts command provides a separate view of workload and service content.

To see the available artifacts for VCF 9.1.2:

```bash
./vcf-download-tool artifacts list \
  --sku VCF \
  --vcf-version 9.1.2 \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![The artifact catalog showing 41 entries, including VKR, Supervisor Services, CLI and DSM](/assets/images/vcf-download-tool/08-all-artifacts.webp)

The lab query returned 41 entries, including vSphere Kubernetes Releases (VKR), Supervisor Services, VKS add-ons, the VCF Consumption CLI, Harbor, Argo CD and VMware Data Services Manager (DSM).

### Filtering a specific component

If you are interested in only one component, add the component identifier from the list. Here is DSM as an example:

```bash
./vcf-download-tool artifacts list \
  --sku VCF \
  --vcf-version 9.1.2 \
  --component DSM \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Filtered artifact query showing the DSM package and its reported size](/assets/images/vcf-download-tool/07-filter-artifacts.webp)

The result returned DSM version 9.1.2.0.25920607 with a reported size of 30.7 GiB.

**Pay attention to the size note in the output:** artifact sizes shown by the list do not include the associated OCI images. The actual download and storage requirements may therefore be larger.

## 7. Downloading a specific binary

Rather than downloading an entire VCF release, I wanted to demonstrate a small, targeted download. Interestingly, the VCF Download Tool appears in the installation catalog as component `VCFDT`. That makes it a convenient example.

I use a separate directory so that the existing depot is not modified. In a real offline depot, choose a persistent storage location with sufficient capacity. The temporary path below is only for this demonstration.

```bash
mkdir -p /tmp/vcf-download-demo
df -h /tmp
```

Then download only the selected component:

```bash
./vcf-download-tool binaries download \
  --sku VCF \
  --vcf-version 9.1.2 \
  --type INSTALL \
  --component VCFDT \
  --depot-store /tmp/vcf-download-demo \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Selective VCFDT download with successful validation and one completed package](/assets/images/vcf-download-tool/10-download-component.webp)

The tool validates the credentials, retrieves supporting metadata, identifies the matching binary, checks disk capacity and downloads the package. The final summary reports one success and zero failures.

Although the package is listed as 508.2 MiB, the pre-check requires considerably more free space. Make sure to allow for metadata and temporary working storage.

This also demonstrates that VCF Download Tool can download its own installation package from the depot. That is a package download, not an in-place self-update; installing or replacing the tool is a separate task.

## 8. Inspecting the downloaded depot

Once the download has completed, inspect the size and file structure:

```bash
du -sh /tmp/vcf-download-demo
find /tmp/vcf-download-demo -type f
```

![The downloaded package and supporting metadata in the PROD depot hierarchy](/assets/images/vcf-download-tool/11-depot-files.webp)

In this test the complete directory occupied approximately 604 MiB. The package is stored under `PROD/COMP/VCFDT/`, alongside a structured set of metadata directories.

| Location | Content |
| --- | --- |
| `PROD/COMP/VCFDT/` | Downloaded VCFDT installation archive |
| `PROD/metadata/manifest/` | Release manifest |
| `PROD/metadata/productVersionCatalog/` | Version catalog and signature |
| `PROD/metadata/Compatibility/` | Compatibility information |
| `PROD/metadata/vsan/hcl/` | vSAN HCL information |

Keep the directory hierarchy intact when preparing content for a depot. Copying only the installation archive does not reproduce the full catalog required by a VCF software depot.

## 9. Downloading metadata only

Sometimes you only need to refresh the catalog and compatibility information, rather than download more software packages.

```bash
./vcf-download-tool metadata download \
  --depot-store /tmp/vcf-download-demo \
  --depot-download-activation-code-file /usr/local/bin/activationcode.txt
```

![Metadata-only download showing the vSAN HCL is already up to date](/assets/images/vcf-download-tool/12-metadata.webp)

The output confirms that the release manifest, product version catalog, compatibility information and vCenter upgrade information are retrieved. The tool skips downloading the vSAN HCL when it is already current.

This is useful for maintaining a depot without unnecessarily downloading large installation packages.

## 10. Making content available to VCF

Downloading the software and making it consumable by VCF are two separate activities. The next step depends on the software depot connection mode:

- **Connected:** VCF retrieves software from Broadcom directly, subject to its configured connectivity.
- **Offline depot:** software is downloaded to a private depot server that the VCF environment can reach.
- **Disconnected:** content is transferred and uploaded to the relevant VCF software depot, such as the VCF Installer or Fleet Depot Service, using the documented workflow.

The VCF Download Tool supports depot-related operations, but their parameters and prerequisites depend on the destination and release. This walkthrough stops at preparing the local content; uploading or deploying it was not part of this test.

For more information, see [VCF 9.1 – Side-loading VCF binaries into VCF Installer & Fleet Depot Service](https://williamlam.com/2026/06/vcf-9-1-side-loading-vcf-binaries-into-vcf-installer-fleet-depot-service-for-air-gapped-environments.html).

## 11. A few troubleshooting tips

Use command-specific help to check options before executing a download:

```bash
./vcf-download-tool binaries download --help
./vcf-download-tool artifacts download --help
./vcf-download-tool esx --help
./vcf-download-tool depot --help
```

If credential validation fails or you receive HTTP 403, check that the activation code belongs to the configured Software Depot ID and that you are using the correct authentication option for the release. See [Broadcom KB 443322](https://knowledge.broadcom.com/external/article/443322/).

If a download fails, check available capacity on the target filesystem:

```bash
df -h /tmp/vcf-download-demo
```

The tool prints its log location at the end of each command. On the Linux appliance used here, it was:

```text
/usr/local/lib/vcf-download-tool/log/vdt.log
```

Use the reported location on your own installation. Avoid posting logs or activation codes publicly, as the contents may contain environment-specific or sensitive information.

## Conclusion

What I like about VCF Download Tool is the control it gives you before you start moving large amounts of software around. You can discover releases, inspect individual components, select a specific package and keep the associated metadata together.

With support for workload artifacts in addition to traditional binaries, it has become a particularly useful utility for managing VCF software in restricted or disconnected environments.

The commands above are a starting point, not a complete design for an offline depot. Always validate release compatibility, storage requirements and the supported depot workflow for your environment.

## References

- [Broadcom Support Portal](https://support.broadcom.com/)
- [VCF Business Services Console](https://vcf.broadcom.com/)
- [Broadcom technical documentation](https://techdocs.broadcom.com/)
- [Broadcom KB 443322 – VCF Download Tool authentication error](https://knowledge.broadcom.com/external/article/443322/)
- [Broadcom KB 460903 – Downloading VCF Consumption CLI artifacts](https://knowledge.broadcom.com/external/article/460903/)
- [William Lam – VCF 9.1 side-loading binaries into VCF Installer and Fleet Depot Service](https://williamlam.com/2026/06/vcf-9-1-side-loading-vcf-binaries-into-vcf-installer-fleet-depot-service-for-air-gapped-environments.html)
