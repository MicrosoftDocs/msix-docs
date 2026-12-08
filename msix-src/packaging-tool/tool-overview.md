---
title: MSIX Packaging Tool Overview
description: This article introduces the MSIX Packaging Tool, which enables you to repackage your existing Windows desktop applications to the MSIX format.
ms.date: 12/03/2026
ms.topic: concept-article
keywords: windows 10, uwp, msix
ms.custom: "RS5, seodec18"
---

# MSIX Packaging Tool 

The MSIX Packaging Tool provides an interactive UI and command-line interface for converting existing desktop installers to MSIX without application source code. This article covers workflows that use this tool.

If you're choosing a packaging solution, start with [MSIX partners](../partners.md) to compare tools and services for your scenario. If you maintain the application, see [Build an MSIX package from source code](../desktop/source-code-overview.md) for build-integrated options instead of capturing an installer for each release.

## Prerequisites

- Windows 10, version 1809 (or later)
- For preview tool builds only, enrollment in the [MSIX Packaging Tool Insider Program](insider-program.md)
- A valid Microsoft account (MSA) alias to access the app from the Microsoft Store 
- Administrator privileges on your PC to run the tool
 
 ## Install
 
For an existing MSIX Packaging Tool workflow, install the tool from its [Microsoft Store listing](https://www.microsoft.com/p/msix-packaging-tool/9n5lw3jbcxkf).

For preview tool builds, follow the [MSIX Packaging Tool Insider Program installation instructions](insider-program.md#install) and sign in to the Store with the Microsoft account enrolled in that program. Windows Insider enrollment doesn't enroll you in this tool-specific program.

MSIX Packaging Tool can be installed from WinGet command-line tool using the command -
```
PS C:\> winget install "MSIX Packaging Tool"
```

MSIX Packaging tool can also be directly downloaded for offline use: 

- [Download 1.2024.405.0 MSIX Packaging Tool](https://download.microsoft.com/download/e/2/e/e2e923b2-7a3a-4730-969d-ab37001fbb5e/MSIXPackagingtoolv1.2024.405.0.msixbundle)  
You can learn more about using the MSIX Packaging Tool in a [disconnected environment here](/windows/msix/packaging-tool/disconnected-environment).

After you have the offline version of the application, you can use [Add-AppxProvisionedPackage](/powershell/module/dism/add-appxprovisionedpackage) to add the app package and license to your machine.

### Example of offline installation
```
PS C:\> Add-AppxProvisionedPackage -Path C:\offline -PackagePath C:\MSIX\MyPackage.msix -LicensePath C:\MSIX\MyLicense.xml
```

## Release information

The offline download above is for version 1.2024.405.0, not a version-independent download. See the [release notes](release-notes/history.md) for documented changes and check the Microsoft Store listing for the available version.

 ## Tasks
 
Here is what you can expect to be able to do with this tool:
 
- Package your favorite application(msi, exe, App-V 5.x and custom scripts) in the MSIX format by launching the tool and selecting the **Application package** icon.
- Create a modification package for a MSIX Package by launching the tool and selecting the **Modification package** icon. 
- Open your MSIX package to view and edit its content/properties by selecting the **Package editor** icon, browsing to the MSIX package, and selecting **Open package**.

## Try it out 

The following articles are tutorials on how to use MSIX Packaging Tool to convert your desktop applications: 

| Article | Description |
|-------|-------------|
| [Create MSIX package from a MSI/App-V file](./create-app-package.md) | This tutorial will go through how to use MSIX Packaging Tool's UI to convert your desktop applications(particularly installers like MSI, EXE or App-V) to a MSIX Package. |
| [Create MSIX package using the command line](package-conversion-command-line.md) | This tutorial will go through how to use MSIX Packaging Tool and the command line to convert your desktop application to a MSIX Package. |
| [Create MSIX package on a remote device](remote-conversion-setup.md) | This article will provide the instructions required to perform the conversion of desktop applications to MSIX packages on a remote device. |

