---
description: Choose a build workflow for creating MSIX packages from application source code or binaries, using partner tools, Visual Studio, or command-line tools.
title: Build an MSIX package from source code
author: Huios
ms.date: 12/03/2026
ms.topic: concept-article
keywords: windows 11, msix, winui, packaging
ms.custom: RS5
---

# Build an MSIX package from source code

If you maintain a Windows application, generate its MSIX package as part of the build and release process. Package the application binaries directly instead of generating an installer and capturing its installation for every release.

If you're still choosing a packaging model, start with the [Windows app packaging overview](/windows/apps/package-and-deploy/packaging/). MSIX packaging doesn't require moving an existing desktop application's UI to UWP.

## Choose a build workflow

| Your project or workflow | Start here |
|---|---|
| You want to use an installer authoring product or integrate packaging into an existing build system. | Evaluate [MSIX partner authoring and build tools](../partners.md#package-authoring-and-build-integration). Check support for your project format, required package features, and build-agent licensing. |
| You have a WinUI app that uses the Windows App SDK. | Use [single-project MSIX](/windows/apps/windows-app-sdk/single-project-msix) when it meets your application's requirements. |
| You have a WPF, Windows Forms, or other desktop application in Visual Studio. | [Set up a Windows Application Packaging Project](desktop-to-uwp-packaging-dot-net.md). |
| You want a framework-independent command-line workflow. | Evaluate [WinApp CLI (public preview)](/windows/apps/dev-tools/winapp-cli/), or use the [Windows SDK packaging tools](../package/manual-packaging-root.md) in your build scripts. WinApp CLI packages application output; it isn't a replacement for capturing an existing installer's changes. |
| You maintain a UWP app. | [Package the app in Visual Studio](../package/packaging-uwp-apps.md). |
| You only have an existing installer. | [Create an MSIX package from an existing installer](../packaging-tool/create-an-msix-overview.md). |

## Prepare, package, and validate

1. Review [what to know before packaging a desktop app](before-packaging-overview.md), including dependencies and packaged runtime behavior.
1. Define the manifest, package identity, publisher, version, architectures, and capabilities. Keep identity and publisher values consistent when producing updates.
1. Generate the package with your selected build tools. Keep packaging configuration in source control alongside the application.
1. Choose a [signing and certificate trust strategy](../package/sign-msix-package-guide.md) that matches your distribution channel. Use development certificates only for testing.
1. [Run, debug, and test](desktop-to-uwp-debug.md) the package on representative target devices. Include installation, application workflows, updates from an earlier version, and uninstall.
1. Automate the process in your build pipeline. For an Azure DevOps example, see [CI/CD pipelines for MSIX builds and deployments](azure-dev-ops.md).

## Integrate with Windows

Package identity enables Windows features that require an application identity. Check the requirements of each API or extension instead of assuming that packaging changes the application's framework or grants every capability.

- [Features that require package identity](/windows/apps/desktop/modernize/modernize-packaged-apps)
- [Integrate a desktop application with package extensions](/windows/apps/desktop/modernize/desktop-to-uwp-extensions)
- [Extend an MSIX application](extend-overview.md)

When the package is ready, choose how to [distribute and manage it](managing-your-msix-deployment-overview.md).
