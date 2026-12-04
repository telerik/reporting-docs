---
title: REST Service Throws a Path Too Long Error When Using File Storage
page_title: Fix Path Too Long Errors in the Reporting REST Service
description: Resolve path-length errors in the Telerik Reporting REST Service by configuring a shorter FileStorage directory and checking server permissions.
type: troubleshooting
slug: rest-service-path-too-long-error-file-storage
tags: telerik reporting, rest service, filestorage, path too long, html5 report viewer, troubleshooting
res_type: kb
---

## Environment

| Version      | Product           | Author                                                                          |
| ------------ | ----------------- | ------------------------------------------------------------------------------- |
| 20.2.26.1007 | Telerik Reporting | [Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova) |

## Description

The REST Service throws a `PathTooLongException` or an error stating that the specified path or filename is too long. An `OperationCanceledException` can accompany this failure, but it does not identify a path-length problem on its own. Confirm that the logs or inner exception report a path-length error before applying this solution. The problem can appear after you deploy or upgrade the application, even when the visible application path appears short.

The REST Service can create additional directories and filenames below its storage directory. Check the complete generated path, not only the application root path.

## Cause

The REST Service stores rendered reports and related assets in its configured storage directory. A long application path, storage path, generated filename, or directory structure can exceed the path limit of the server environment.

`FileStorage` uses the current user's temporary directory when you create it without a directory argument. You can provide an explicit directory to control where the service stores its files.

## Solution

Configure `FileStorage` to use a short directory on the server.

1. Create a directory with a short path outside deeply nested application folders.
2. Grant the IIS Application Pool identity read, write, and modify permissions on the directory.
3. Locate the existing `ReportServiceConfiguration` that the REST Service uses.

    For ASP.NET, update the configuration assigned to the controller's `ReportServiceConfiguration` property. For ASP.NET Core, update the `IReportServiceConfiguration` registration in `Program.cs` or `Startup.cs`.

    Replace only the `Storage` entry in its object initializer with the following line. Retain the existing `HostAppId`, report source resolver, and other settings:

    ```csharp
    Storage = new Telerik.Reporting.Cache.File.FileStorage(@"C:\ReportingCache"),
    ```

4. Restart the application and render the report again.

>important `FileStorage` supports single-instance deployments only. Use a storage implementation that supports multiple instances when you deploy the REST Service to multiple servers or containers.

If the error continues, ask your server administrator to verify whether the Windows environment and application support long paths. When supported by your environment, the administrator can enable long paths in the registry:

1. Open the Registry Editor.
2. Go to `HKEY_LOCAL_MACHINE\SYSTEM\CurrentControlSet\Control\FileSystem`.
3. Set `LongPathsEnabled` to `1`.
4. Restart the server or application as required by your server policy.

## Notes

The custom `FileStorage` directory must be writable by the identity that runs the application. Do not use a directory that the application cannot access.

The short-path configuration does not make `FileStorage` suitable for a multi-instance deployment. Review the [REST Service storage options]({%slug telerikreporting/using-reports-in-applications/host-the-report-engine-remotely/telerik-reporting-rest-services/rest-service-storage/overview%}) before selecting a different storage implementation.

## See Also

* [Implementing the ReportsController in an ASP.NET application](slug:telerikreporting/using-reports-in-applications/host-the-report-engine-remotely/telerik-reporting-rest-services/asp.net-web-api-implementation/how-to-implement-the-reportscontroller-in-an-application)
* [Configuring REST Service storage](slug:telerikreporting/using-reports-in-applications/host-the-report-engine-remotely/telerik-reporting-rest-services/rest-service-storage/overview)
