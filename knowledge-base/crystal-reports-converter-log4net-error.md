---
title: Crystal Reports Converter Fails to Load log4net.dll
page_title: Troubleshooting log4net.dll Errors in the Crystal Reports Converter
description: Resolve log4net.dll errors in the Telerik Reporting Crystal Reports Converter by checking the Crystal Reports Runtime, redirects, and architecture.
type: troubleshooting
slug: crystal-reports-converter-log4net-error
tags: telerik, reporting, crystal reports, converter, log4net, troubleshooting
res_type: kb
---

## Environment

| Version | Product | Author | 
| ---- | ---- | ---- | 
| 20.3.26.1110 | Telerik Reporting |[Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova)| 

## Description

The Crystal Reports Converter fails when you convert a `.rpt` file and reports that it cannot load `log4net.dll` or one of its dependencies. The error can occur when the Crystal Reports Runtime is missing, incorrectly installed, built for a different architecture, or uses assembly versions that do not match the converter.

For example, the error can contain the following assembly identity:

```text
Could not load file or assembly 'log4net, Version=1.2.10.0, Culture=neutral, PublicKeyToken=692fbea5521e1304' or one of its dependencies.
```

## Cause

The Crystal Reports assemblies used by the converter depend on `log4net.dll`. The required `log4net.dll` assembly has version `1.2.10.0` and public key token `692fbea5521e1304`. The Crystal Reports Runtime installer registers this assembly in the Global Assembly Cache (GAC).

The error can occur when the required assembly is missing, the Crystal Reports Runtime installation is corrupted, or the application loads a later runtime assembly without the required binding redirects. The converter also requires the application architecture to match the architecture of the installed Crystal Reports Runtime.

## Solution

Complete the following steps in the computer where you run the conversion:

1. Verify that the Crystal Reports Runtime is installed. The Crystal Reports assemblies are not distributed with Telerik Reporting. If the runtime is missing or corrupted, install or repair it with the appropriate Crystal Reports Runtime installer.
2. Check that the installed runtime contains `log4net.dll` version `1.2.10.0` with public key token `692fbea5521e1304`. Do not assume that a `log4net.dll` package with the same version is equivalent. Assemblies with the same name and version can have different public key tokens.
3. If the installed Crystal Reports Runtime uses a later assembly version, add binding redirects to the configuration file of the application that performs the conversion:

   * For the Standalone Report Designer, update `Telerik.ReportDesigner.exe.config` or `Telerik.ReportDesigner.x86.exe.config` next to the executable that you run.
   * For the Visual Studio Report Designer, update `devenv.exe.config` in the Visual Studio installation directory.

   The redirects must point to the Crystal Reports Runtime assemblies installed on the computer. A binding redirect changes the assembly version, not its public key token. Redirect `log4net.dll` only to a compatible version with the requested public key token (`692fbea5521e1304` for the error above). If the installed assembly has a different token, install or repair the Crystal Reports Runtime that supplies the required assembly identity. See [the Crystal Reports converter configuration guidance](slug:telerikreporting/designing-reports/converting-reports-from-other-reporting-solutions/crystal-reports-converter) for the binding-redirect structure.

4. Match the application architecture to the Crystal Reports Runtime architecture:

   * For the 32-bit Crystal Reports Runtime, run `Telerik.ReportDesigner.x86.exe`.
   * For the 64-bit Crystal Reports Runtime, run `Telerik.ReportDesigner.exe`.
   * For the Visual Studio Report Designer in Visual Studio 2022 or later, use the 64-bit Crystal Reports Runtime because `devenv.exe` is 64-bit.

5. Restart the Standalone Report Designer or Visual Studio, and run the conversion again.

>note The converter can process multiple reports programmatically, but each converted report still requires review of the conversion messages and output. For bulk conversion guidance, see [converting Crystal Reports programmatically](slug:crystal-reports-convert-programmatically).

## See Also

* [Converting SAP Crystal Reports](slug:telerikreporting/designing-reports/converting-reports-from-other-reporting-solutions/crystal-reports-converter)
* [Legacy Crystal Reports binding redirects for Telerik Reporting R3 2019 and earlier](slug:converting-reports-from-various-versions-of-crystalreports)
