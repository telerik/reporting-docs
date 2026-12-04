---
title: Web Reporting Assets
page_title: Loading Report Viewer and Designer Assets
description: "Learn how to load Telerik Reporting viewer and designer assets from NuGet packages, npm CDNs, REST services, or local files."
slug: telerikreporting/getting-started/installation/cdn-assets
tags: html5,reportviewer,webreportdesigner,kendo,cdn,assets
published: True
position: 9
reportingArea: General
components: [general]
---

# HTML5 Report Viewer and Web Report Designer Assets

Load the HTML5 Report Viewer and Web Report Designer scripts from an npm CDN or from the REST service that hosts them.

For Web Report Designer applications that do not use the Blazor package and use only the default Reporting widgets, you can use the Reporting-supplied Kendo UI subset instead of the full Kendo UI script.

You can also use a locally hosted copy of `webReportDesigner.kendo-{{site.buildversion}}.min.js`.

Copy the file from `C:\Program Files (x86)\Progress\Telerik Reporting {{site.suiteversion}}\Html5\ReportDesigner\js` and load it in place of the Kendo UI script. Keep the theme and other Reporting scripts. 

See [why the Reporting subsets avoid separate Kendo license validation](slug:kendo-jquery-license-warning-aspnetcore-reporting#cause).

> note The separate Kendo UI script from the public CDN used for the Web Report Designer is not prelicensed. Apply your Kendo UI for jQuery license as described in [Setting Up Your License Key](https://www.telerik.com/kendo-jquery-ui/documentation/intro/installation/using-license-code).

## HTML5 Report Viewer

Add the following assets to the page in order. The Kendo UI script provides the viewer's Kendo UI assets, so do not also load a separate Kendo UI script.

- Ocean Blue theme stylesheet:

	```html
	<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@progress/kendo-theme-default@{{site.kendothemeversion}}/dist/default-ocean-blue.css">
	```

- jQuery:

	```html
	<script src="https://code.jquery.com/jquery-{{site.jqueryversion}}.min.js"></script>
	```

- Kendo UI script for the Report Viewer:

	```html
	<script src="https://cdn.jsdelivr.net/npm/@progress/telerik-jquery-report-viewer@{{site.spaviewerversion}}/dist/js/telerikReportViewer.kendo.min.js"></script>
	```

- Report Viewer script:

	```html
	<script src="https://cdn.jsdelivr.net/npm/@progress/telerik-jquery-report-viewer@{{site.spaviewerversion}}/dist/js/telerikReportViewer.min.js"></script>
	```

## Web Report Designer

For Blazor applications, the `Telerik.WebReportDesigner.Blazor` NuGet package includes the Web Report Designer client assets as static web assets. Load the Kendo UI subset from `_content/Telerik.WebReportDesigner.Blazor/js/webReportDesigner.kendo.min.js` and load the related viewer and designer scripts from the same package path.

For the available distribution methods after November 11, 2026, see [using the Reporting Kendo bundle after the CDN change](slug:using-reporting-kendo-bundle-after-cdn-change).

For applications that do not use the Blazor package, add the following assets to the page in order. The designer's Kendo UI script provides the required Kendo UI assets, so do not also load a separate Kendo UI script.

- Ocean Blue theme stylesheet:

	```html
	<link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/@progress/kendo-theme-default@{{site.kendothemeversion}}/dist/default-ocean-blue.css">
	```

- jQuery:

	```html
	<script src="https://code.jquery.com/jquery-{{site.jqueryversion}}.min.js"></script>
	```

- Kendo UI script for the Web Report Designer:

	```html
	<script src="https://cdn.jsdelivr.net/npm/@progress/telerik-web-report-designer@{{site.spaviewerversion}}/dist/js/webReportDesigner.kendo.min.js"></script>
	```

- Report Viewer script:

	```html
	<script src="https://cdn.jsdelivr.net/npm/@progress/telerik-jquery-report-viewer@{{site.spaviewerversion}}/dist/js/telerikReportViewer.min.js"></script>
	```

- Web Report Designer script:

	```html
	<script src="https://cdn.jsdelivr.net/npm/@progress/telerik-web-report-designer@{{site.spaviewerversion}}/dist/js/webReportDesigner.min.js"></script>
	```

Keep the package versions aligned with the Web Report Designer REST service. The Web Report Designer npm package does not contain the Report Viewer resources.

Alternatively, after loading jQuery, use the following URLs with the REST service that hosts your Web Report Designer:

1. Kendo UI: `https://cdn.jsdelivr.net/npm/@progress/kendo-ui@{{site.kendosubsetversion}}/umd/kendo.all.min.js`
1. Report Viewer: `/api/reportdesigner/resources/js/telerikReportViewer`
1. Web Report Designer: `/api/reportdesigner/designerresources/js/webReportDesigner`

If your REST service uses a different path, replace `/api/reportdesigner` with that path.
