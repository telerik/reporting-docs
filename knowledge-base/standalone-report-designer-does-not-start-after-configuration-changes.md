---
title: Standalone Report Designer Does Not Start After Configuration Changes
page_title: Fix Standalone Report Designer Configuration Errors
description: Resolve Standalone Report Designer startup errors caused by malformed XML in the designer configuration file and incorrect Reporting settings.
type: troubleshooting
slug: standalone-report-designer-does-not-start-after-configuration-changes
tags: standalone report designer, configuration, xml, startup error, troubleshooting
res_type: kb
---

## Environment

| Version | Product | Author | 
| ---- | ---- | ---- | 
| 20.3.26.1110 | Standalone Report Designer |[Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova)| 

## Description

The Standalone Report Designer does not start after you modify its configuration file. The application log can contain `System.Xml.XmlException` or `ConfigurationErrorsException` errors during startup.

The problem occurs when the configuration file contains invalid XML or places a Reporting setting outside the `Telerik.Reporting` configuration section.

## Possible Cause

Quotation marks inside an XML attribute can terminate the attribute value before the connection string ends. Also, the casing of the XML attributes can be wrong. They are usually in `camelCase`.

## Solution

Locate the configuration file for your designer version. 

    - For .NET Framework, use `[InstallDir]/Report Designer/Telerik.ReportDesigner.exe.config`. 
    - For .NET, use `[InstallDir]/Report Designer/.NET/Telerik.ReportDesigner.Net.dll.config`. Replace `[InstallDir]` with your Telerik Reporting installation directory.

    Before modifying the configuration file, create a backup copy. Then correct the XML and restart the designer.

Below is a sample snippet of a valid XML of the connection strings:

```xml
  <connectionStrings>
    <add name="Telerik.Reporting.Examples.CSharp.Properties.Settings.TelerikConnectionString"
        connectionString="Data Source=.\SQLEXPRESS;Initial Catalog=AdventureWorks;Integrated Security=True"
        providerName="System.Data.SqlClient" />
  </connectionStrings>
```

If your connection strings have quotation marks, and if they do, remove or escape those with `&quot;`. For example:

```xml
<connectionStrings>
    <add name="Telerik.Reporting.Examples.CSharp.Properties.Settings.TelerikConnectionString"
         connectionString="Data Source=&quot;server name&quot;;Initial Catalog=AdventureWorks;Integrated Security=SSPI"
         providerName="System.Data.SqlClient" />
</connectionStrings>
```

Save the configuration file and restart the designer. If the designer still does not start, follow the [Standalone Report Designer crash troubleshooting steps](slug:telerikreporting/designing-reports/report-designer-tools/desktop-designers/standalone-report-designer/standalone-report-designer-problems).

## See Also

* [Configure the Standalone Report Designer](slug:telerikreporting/designing-reports/report-designer-tools/desktop-designers/standalone-report-designer/configuration/overview)
* [Configure Reporting settings](slug:telerikreporting/designing-reports/report-designer-tools/desktop-designers/standalone-report-designer/configuration/report-designer-configuration)
