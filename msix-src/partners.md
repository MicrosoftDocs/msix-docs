---
title: MSIX partners
description: Find third-party tools and services for MSIX package authoring, conversion, testing, and deployment.
ms.date: 12/03/2026
ms.topic: article
keywords: windows 11, msix, packaging, partners
ms.custom: RS5
---

# MSIX partners

Third-party providers offer tools and services to help you create, test, and deploy MSIX packages. Start with the category that matches your task. If you have an existing installer, see [Package a desktop app using third-party tools](desktop/desktop-to-uwp-third-party-installer.md) for a workflow and evaluation checklist.

The following lists are not exhaustive or ranked. Product features, supported environments, licensing, and support terms vary by provider and edition. Follow each provider's documentation and confirm that its current offering meets your requirements before you purchase a tool or plan a migration.

## Package authoring and build integration

Use these tools when you maintain application binaries or an installer project and want to build MSIX packages as part of your release process.

| Product | Provider | MSIX scenario |
|---|---|---|
| [Advanced Installer](https://www.advancedinstaller.com/msix-packaging.html) | Caphyon | Create MSIX packages, convert existing installers, or generate MSI and MSIX builds from one project. |
| [FireGiant MSIX Extension](https://docs.firegiant.com/heatwave/build-tools/msix/) | FireGiant | Build MSI and MSIX packages from WiX source code with HeatWave Build Tools. |
| [InstallAware](https://www.installaware.com/) | InstallAware | Build MSIX packages alongside other installer formats. |
| [InstallShield](https://www.revenera.com/install/products/installshield) | Revenera | Author MSIX packages or convert MSI installers, with build automation and Package Support Framework support. |
| [Master Packager Dev](https://www.masterpackager.com/developer) | Master Packager | Build MSI and MSIX packages from application binaries and a JSON project in a command-line or CI/CD workflow. |
| [RAD Studio](https://docwiki.embarcadero.com/RADStudio/Athens/en/Windows_MSIX_Support) | Embarcadero | Create MSIX packages for Windows applications from the IDE. |

For Microsoft build tools, see [Build an MSIX package from source code](desktop/source-code-overview.md).

## Repackaging, compatibility, and testing

Use these products to assess and convert existing applications, edit packages, or automate packaging and validation across an application portfolio.

Advanced Installer and InstallShield also support installer conversion. See [Package authoring and build integration](#package-authoring-and-build-integration) for those products.

| Product | Provider | MSIX scenario |
|---|---|---|
| [Access Capture](https://accessitautomation.com/products/access-capture/capture-packaging/) | Access IT Automation | Automate MSIX packaging from installers or application files, including signing and app attach image creation. |
| [AdminStudio](https://www.flexera.com/products/adminstudio) | Flexera | Prepare and convert application packages, with MSIX editing and compatibility remediation tools. |
| [appCURE Studio](https://appcure.io/appcure-studio/) | appCURE | Capture and convert applications to MSIX, edit packages, apply compatibility fixes, and test app attach images. |
| [RayPack Studio](https://docs.raynet.de/raypack-studio/raypack/latest/user-guide/en/building__appinstaller_files.htm) | Raynet | Build and sign MSIX packages and create associated App Installer files. |
| [WorkspaceDNA](https://www.workspacedna.com/platform) | WorkspaceDNA, formerly Rimo3 | Assess, convert, and test applications, including MSIX conversion and deployment preparation. |

## Packaging services

If you need a provider to perform packaging work rather than a tool to operate yourself, discuss MSIX requirements, test coverage, deliverables, and ongoing package maintenance with the provider.

| Provider | MSIX scenario |
|---|---|
| [Camwood](https://camwood.com/application-packaging/) | Application assessment, MSIX packaging, quality review, user acceptance testing, and deployment services. |
| [Readiness](https://applicationreadiness.com/) | Managed application packaging and testing services, including MSIX output. |
| [Revacom (AppTimized)](https://revacom.com/) | Application packaging and lifecycle services, including MSIX among the supported packaging formats. |

## Deployment and management

Deployment tooling serves a different purpose from package creation. For example, [AppVentiX](https://appventix.com/) manages and delivers existing MSIX and App-V applications. Confirm separately whether a provider offers the package authoring or conversion services you need.

For Microsoft deployment options, see [Manage your MSIX deployment](desktop/managing-your-msix-deployment-overview.md).

## Evaluate a provider

Before committing to a product or service:

- Confirm explicit **MSIX** support. MSI, APPX, Intune Win32 (`.intunewin`), and MSIX are not interchangeable formats.
- Check support for your target Windows releases, processor architectures, application dependencies, and deployment environment.
- Confirm which edition includes the required conversion, Package Support Framework, signing, automation, and testing features.
- Agree how signing keys are protected, where application files and test data are processed, and who maintains packages after delivery.
- Pilot representative applications and validate installation, updates, runtime behavior, and removal on your target devices.
