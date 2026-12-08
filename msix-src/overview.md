---
title: What is MSIX?
description: MSIX is the modern Windows app packaging format. Learn how it works, what it enables, and how to get started packaging your app.
ms.date: 12/03/2026
ms.topic: overview
keywords: windows 11, windows 10, uwp, msix, package identity, winui 3, winapp cli
---

# What is MSIX?

MSIX is the modern Windows app packaging format. For compatible Windows apps, it provides package-managed installation and removal, support for updates, and access to Windows platform features that require a package identity.

**Package identity** is a key concept. An MSIX package declares the identity Windows uses to identify your app. Some Windows APIs and extension points require package identity. Check the requirements for your scenario in [Features that require package identity](/windows/apps/desktop/modernize/modernize-packaged-apps).

Choose packaging and distribution separately. Microsoft Store and enterprise management tools also support other installer formats; MSIX isn't a prerequisite for every distribution channel.

If you're not sure whether to package your app or which packaging model to use, start with the [Packaging decision guide](/windows/apps/package-and-deploy/packaging/).

## Key features

* **Reliable install and uninstall.** MSIX delivers a 99.96% install success rate across millions of installs and guarantees a clean uninstall with no leftover files or registry entries.
* **Differential updates.** Only changed 64 KB blocks are downloaded on update, minimizing network impact and update time.
* **Disk space efficiency.** Shared files across apps are managed by Windows; each app remains independent so updates don't affect other apps.
* **Containerized execution.** Apps run in a lightweight container with virtual file system and registry, and Windows virtualizes or redirects certain file system and registry writes to reduce system impact. See [MSIX containerization overview](msix-containerization-overview.md).
* **Enterprise-ready.** Full support for deployment via Intune, Configuration Manager, and the [Enterprise Modern App Management CSP](/windows/client-management/mdm/enterprisemodernappmanagement-csp).

## Get started

| Goal | Start here |
|---|---|
| Find a packaging tool or service | [MSIX partners](partners.md) |
| Package an app you maintain | [Build an MSIX package from source code](desktop/source-code-overview.md) |
| Convert an existing installer to MSIX | [Choose a conversion tool or service](packaging-tool/create-an-msix-overview.md) |
| Package and sign from the command line | [WinApp CLI (public preview)](/windows/apps/dev-tools/winapp-cli/) or [Windows SDK packaging tools](package/manual-packaging-root.md) |
| Deliver updates without the Store | [App Installer](app-installer/app-installer-root.md) |
| Decide between packaged and unpackaged | [Packaging decision guide](/windows/apps/package-and-deploy/packaging/) |
| Understand package types | [MSIX package types](package/package-types.md) |
| Deploy to enterprise devices | [Enterprise deployment overview](desktop/managing-your-msix-deployment-overview.md) |

## Highlights

* **Partner tools and services.** Explore [MSIX partners](partners.md) for package authoring, installer conversion, compatibility testing, and packaging services.
* **Build integration.** [Build packages from application source or binaries](desktop/source-code-overview.md) using partner tools, Visual Studio, or command-line tools. [WinApp CLI](/windows/apps/dev-tools/winapp-cli/) is a public-preview option for command-line packaging and signing.
* **Apply runtime fixes.** The [Package Support Framework](psf/package-support-framework-overview.md) lets you apply compatibility fixes to packaged apps without modifying the source code.
* **Cross-platform SDK.** The open source [MSIX SDK](msix-sdk/sdk-overview.md) provides APIs to verify, validate, and unpack MSIX packages on any platform.

## Inside an MSIX package

![MSIX Package Diagram](package/images/msixpackage.png)

### Payload files

Payload files are files stored in and delivered by the package, including executable code, libraries, assets, configuration files, and resources.

### Footprint files

Footprint files are package metadata and infrastructure files that describe, validate, or support the payload. Core footprint files include:

- **AppxManifest.xml** declares the package identity, dependencies, capabilities, visual elements, and extension points.
- **AppxBlockMap.xml** lists package files with cryptographic hashes for each 64 KB block. Windows uses it for differential updates and integrity verification.
- **AppxSignature.p7x** contains the package signature. All MSIX packages must be signed before installation.

Other footprint files are present only when a package uses the corresponding feature. For example, `AppxContentGroupMap.xml` describes content groups for a streaming install, and `AppxMetadata\CodeIntegrity.cat` contains code-integrity metadata.

The Windows packaging APIs distinguish payload files from footprint files.

For package architecture and deployment behavior, see [MSIX package types](package/package-types.md), [Package storage volumes](package/package-volumes.md), and [Package registration and lifetime](package/package-lifetime.md).

## Supported platforms

For a full list of supported platforms, see [MSIX features and supported platforms](supported-platforms.md).

## Validation, testing, and troubleshooting

For testing and common errors, see the [MSIX troubleshooting guide](msix-troubleshooting-guide.md) and [MSIX validation and testing overview](desktop/validation-overview.md).

## Benefits of app containers

Apps packaged with MSIX can be configured to run in a lightweight app container that isolates the process using file system and registry virtualization. For a full explanation of what the container changes and how to work with it, see [MSIX containerization overview](msix-containerization-overview.md).
