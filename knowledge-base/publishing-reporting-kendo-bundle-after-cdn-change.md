---
title: Using the Reporting Kendo Bundle After the November 11, 2026 CDN Change
description: Learn how to use the Reporting Kendo bundle for the Blazor Web Report Designer after the November 11, 2026 CDN change.
type: how-to
page_title: Using the Reporting Kendo Bundle for the Blazor Web Report Designer
slug: using-reporting-kendo-bundle-after-cdn-change
tags: web report designer, blazor, kendo bundle, cdn, static assets
res_type: kb
---

## Environment

| Version      | Product           | Author                                                                          |
| ------------ | ----------------- | ------------------------------------------------------------------------------- |
| 20.3.26.1110 | Telerik Reporting | [Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova) |

## Description

If your application loaded the Reporting Kendo bundle from the Telerik CDN, use another distribution method after November 11, 2026. The available options include package static assets, an npm package or CDN, the Web Report Designer REST service, and local hosting.

## Solution

Update your application's bundle reference to use one of the following sources:

1. **Blazor NuGet package**—Reference the `Telerik.WebReportDesigner.Blazor` package and serve the bundle from the following path:

   `_content/Telerik.WebReportDesigner.Blazor/js/webReportDesigner.kendo.min.js`

   The package also contains the Web Report Designer, Report Viewer, stylesheet, and icon resources.

1. **npm package or npm CDN**—Install the `@progress/telerik-web-report-designer` npm package or serve its `dist/js/webReportDesigner.kendo.min.js` file through an npm CDN such as jsDelivr:

   `https://cdn.jsdelivr.net/npm/@progress/telerik-web-report-designer@{{site.spaviewerversion}}/dist/js/webReportDesigner.kendo.min.js`

   Use the package version that matches the Telerik Reporting service. The npm package does not contain the Report Viewer resources.

1. **REST service**—Serve the bundle from the `designerresources` endpoint of the Web Report Designer REST service:

   `/api/reportdesigner/designerresources/js/webReportDesigner.kendo.min.js`

   Replace `/api/reportdesigner` with the path of your service.

1. **MSI and local hosting**—Copy the Reporting Kendo bundle from the Reporting installation folder and serve it from your application or another internal location. The default folder is:

   `C:\Program Files (x86)\Progress\Telerik Reporting {VERSION}\Html5\ReportDesigner\js`

Keep the bundle version aligned with the Web Report Designer service and the other client resources.

>important The `Telerik.WebReportDesigner.Blazor` package does not contain the designer back end. Host the Web Report Designer REST service separately or connect the component to a Telerik Report Server instance.

## Notes

The npm package contains the Web Report Designer resources but not the Report Viewer resources. The Blazor NuGet package includes the viewer resources required by the Blazor Web Report Designer.

For applications that do not use the Blazor package, you can continue to load the Kendo UI subset and Web Report Designer scripts from the REST service or from locally hosted files. For the complete asset-loading options, see [the Web Report Designer asset guide](slug:telerikreporting/getting-started/installation/cdn-assets).

## See Also

* [Setting up the Blazor Web Report Designer](slug:telerikreporting/designing-reports/report-designer-tools/web-report-designer/how-to-set-up-in-blazor-application)
* [Loading Web Report Designer assets](slug:telerikreporting/getting-started/installation/cdn-assets)
