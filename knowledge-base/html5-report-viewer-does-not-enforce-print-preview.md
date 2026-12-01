---
title: Preventing Users from Switching View Modes in the HTML5 Report Viewer
description: Learn how to prevent users from switching between Interactive View and Print Preview in the Telerik HTML5 Report Viewer with a custom template or CSS.
type: how-to
page_title: Enforcing Print Preview in the HTML5 Report Viewer
slug: html5-report-viewer-enforce-print-preview
tags: html5 report viewer, print preview, interactive view, custom template
res_type: kb
---

## Environment

| Version | Product | Author | 
| ---- | ---- | ---- | 

| 20.3.26.1110 | Telerik Reporting |[Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova)| 

## Description

The HTML5 Report Viewer displays a command that lets users switch between Interactive View and Print Preview. You can remove the command from a custom viewer template or hide it with CSS.

## Solution

Choose one of the following approaches to prevent users from switching the view mode:

### Removing the Command from a Custom Template

Use a custom viewer template when you want to remove the command from the HTML structure.

1. Copy the default HTML5 Report Viewer template to your application.
2. In the copied template, find the button with the `data-command="telerik_ReportViewer_togglePrintPreview"` attribute.
3. Remove the button from the template.
4. Set the viewer's `templateUrl` property to the location of the copied template.

The following example shows the button to remove:

```html
<button data-command="telerik_ReportViewer_togglePrintPreview"
        title="menuPrintPreviewTitle">
</button>
```

For more information about creating and loading a custom template, see [providing custom templates for the HTML5 Report Viewer](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/html5-report-viewer/customizing/styling-and-appearance/providing-custom-templates).

>important Review the custom template after you upgrade Telerik Reporting. The default viewer template can change between versions.

### Hiding the Command with CSS

Use CSS when you only need to hide the command visually:

```css
.trv-nav [data-command="togglePrintPreview"] {
    display: none;
}
```

This approach hides the command visually, but the element remains in the webpage. Users can still find it by inspecting the webpage with browser developer tools.

## Notes

Print Preview uses the report page settings and physical pagination. Interactive View uses soft pagination for screen-based viewing. For more information, see [the differences between Interactive View and Print Preview](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/interactive-vs.-print-layout).

## See Also

* [Replacing the report on export in the HTML5 Report Viewer](slug:replace-report-on-export-in-html5-report-viewer)
