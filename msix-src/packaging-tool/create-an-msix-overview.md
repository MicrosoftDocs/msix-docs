---
title: Create an MSIX package from an existing installer
description: Choose a tool or packaging service to convert an existing desktop installer to MSIX, then plan compatibility, signing, testing, and deployment.
ms.date: 12/03/2026
ms.topic: concept-article
keywords: msix
---

# Create an MSIX package from an existing installer

If you have a desktop application installer but don't maintain the source code, you can use a packaging tool or service to create an MSIX package. Start by choosing an approach that fits your application, target devices, and support requirements.

If you maintain the application, prefer [building MSIX from source code or application binaries](../desktop/source-code-overview.md) as part of your release process rather than capturing the installer for each release.

## Choose a tool or service

Start with [MSIX partners](../partners.md) to evaluate products and services for conversion, compatibility fixes, testing, and automation.

| Requirement | Start here |
|---|---|
| Convert an existing installer or automate packaging across an application portfolio. | [Repackaging, compatibility, and testing tools](../partners.md#repackaging-compatibility-and-testing) |
| Have a provider package and test applications for you. | [Packaging services](../partners.md#packaging-services) |
| Understand the third-party packaging workflow. | [Package a desktop app using third-party tools](../desktop/desktop-to-uwp-third-party-installer.md) |
| Continue a workflow that uses the Microsoft MSIX Packaging Tool. | [MSIX Packaging Tool reference and tutorials](tool-overview.md) |

Product capabilities and licensing differ. Confirm that your selected offering supports the MSIX features and target environments you need. Don't assume that MSI packaging or application deployment support includes MSIX conversion.

## Plan the conversion

1. **Assess compatibility.** [Evaluate the installer](know-your-installer.md) and review [MSIX requirements](../desktop/desktop-to-uwp-prepare.md). Identify dependencies and installation actions that need to be represented in the package manifest or handled separately.
1. **Prepare an isolated environment.** Follow the packaging provider's guidance to avoid capturing unrelated changes. See [Prepare your environment for conversion](prepare-your-environment.md) for considerations when using the MSIX Packaging Tool.
1. **Create and review the package.** Check the package identity, publisher, entry points, dependencies, and capabilities. If needed, use the [Package Support Framework](../psf/package-support-framework-overview.md) to address supported runtime compatibility issues.
1. **Sign and establish trust.** Follow the [MSIX signing guide](../package/sign-msix-package-guide.md). Keep test certificates separate from production signing.
1. **Validate and deploy.** [Test application behavior](../desktop/desktop-to-uwp-debug.md), updates, and uninstall on representative devices before choosing a [deployment method](../desktop/managing-your-msix-deployment-overview.md).

Conversion is not a guarantee of application compatibility. Validate the application's runtime behavior and required integrations, not just whether a tool can produce an MSIX file.

## Existing MSIX Packaging Tool workflows

The tool-specific instructions remain available:

- [MSIX Packaging Tool overview and installation](tool-overview.md)
- [Prepare your conversion environment](prepare-your-environment.md)
- [Create a package from a desktop installer](create-app-package.md)
- [Convert from the command line](package-conversion-command-line.md)
- [Known issues and troubleshooting](tool-known-issues.md)
- [Release notes](release-notes/history.md)
