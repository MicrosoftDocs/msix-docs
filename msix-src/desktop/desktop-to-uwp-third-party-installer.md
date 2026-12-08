---
description: Choose a third-party MSIX packaging tool or service and plan how to package, sign, test, and deploy a desktop application.
title: Package a desktop app using third-party tools
ms.date: 12/03/2026
ms.topic: how-to
keywords: windows 11, msix, packaging, partners
ms.custom: RS5
---

# Package a desktop app using third-party tools

Third-party MSIX tools and packaging services can help you author packages, convert existing installers, apply compatibility fixes, and automate testing. Use the [MSIX partner directory](../partners.md) to find providers by scenario and follow the provider's instructions for its product.

Packaging a desktop app as MSIX doesn't require converting its user interface to UWP. However, the app must meet MSIX requirements and work correctly in its target environment. A packaging tool cannot make every installer or application compatible automatically.

## Choose a packaging approach

| Your starting point | Approach |
|---|---|
| You maintain application binaries or an installer project. | Evaluate [package authoring and build integration tools](../partners.md#package-authoring-and-build-integration). Generate MSIX as part of your build instead of repeatedly capturing an installation. |
| You have an existing installer but don't maintain the application source. | Evaluate [repackaging and testing tools](../partners.md#repackaging-compatibility-and-testing) to capture the installation and assess compatibility. |
| You need someone to deliver tested packages. | Evaluate [packaging services](../partners.md#packaging-services) and agree on supported applications, package formats, signing, testing, and maintenance. |
| You already have a tested, signed MSIX package. | Choose a [deployment approach](managing-your-msix-deployment-overview.md). Deployment support alone doesn't mean a product can create MSIX packages. |

For Microsoft build options, see [Build an MSIX package from source code](source-code-overview.md). The [MSIX Packaging Tool documentation](../packaging-tool/tool-overview.md) remains available for workflows that use that tool.

## Prepare the application

1. Review [Prepare to package a desktop app](desktop-to-uwp-prepare.md) and [Understand how packaged desktop apps run](desktop-to-uwp-behind-the-scenes.md). Identify dependencies, services, custom installation actions, and integrations that need changes.
1. For installer conversion, [evaluate the installer](../packaging-tool/know-your-installer.md) and prepare an isolated environment following the provider's guidance. Capture only the installation changes that belong in the package.
1. Define the package identity, publisher, versioning, target architectures, and distribution channel. Keep identity and signing consistent across updates.

## Create and sign the package

Follow the provider's instructions to build or convert the application. Review the generated manifest, application entry points, dependencies, and requested capabilities.

If the packaged app has runtime compatibility problems, determine whether it needs code changes or [Package Support Framework](../psf/package-support-framework-overview.md) fixes. Confirm which fixes the selected product supports.

Plan signing before distribution. A certificate used for local testing is not a production trust strategy. See the [MSIX package signing guide](../package/sign-msix-package-guide.md) for signing options and certificate trust requirements.

## Validate and deploy

Test on clean devices or virtual machines that represent your target environment, not only on the packaging machine. Check:

- Installation, launch, and the application's main workflows.
- File and registry access, services, extensions, and application dependencies.
- Updates from the previous production version, including user data preservation.
- Signing and certificate trust under your intended deployment policies.
- Uninstall behavior and the application's interaction with other installed software.

See [Run, debug, and test a packaged desktop app](desktop-to-uwp-debug.md). After validation, choose how to [distribute and manage the package](managing-your-msix-deployment-overview.md).
