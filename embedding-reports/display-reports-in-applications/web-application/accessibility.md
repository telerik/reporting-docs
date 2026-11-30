---
title: Accessibility
page_title: Accessibility features in Telerik Reporting
description: "Find out what accessibility features are supported in the HTML5-based viewers and HTML5-rendered report contents, and use this information to support accessibility and VPAT reviews. Understand how to set up accessibility and what its known limitations are."
slug: telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/accessibility
tags: HTML5, accessibility, VPAT, Section 508, WCAG
published: True
position: 13
previous_url: /html5-report-viewers-accessibility-support
reportingArea: General
components: [general]
---

<style>
table th:first-of-type {
	width: 30%;
}
</style>

# Accessibility Overview

Telerik Reporting aims to provide a reporting solution accessible to a wider user audience. This includes users with motor control restrictions and those working with assistive technologies. In our product, we follow the recommended practices in [Section 508 of the Rehabilitation Act](https://www.section508.gov/) and [Web Content Accessibility Guidelines (WCAG) 2.0](https://www.w3.org/TR/WCAG20/), building our web content according to standards set by [WAI-ARIA](https://www.w3.org/WAI/ARIA/apg/).

> tip This article provides product accessibility information that may support accessibility questionnaires and Voluntary Product Accessibility Template (VPAT) reviews. It is not a VPAT or a legal compliance statement.

## Setting up accessibility features in HTML5-based viewers

The accessibility features are enabled or disabled using an optional boolean parameter named **enableAccessibility** (the exact letter casing varies among the HTML5-based viewers). The default value of this property is **false** (no additional accessibility markup is emitted). This option also affects the accessibility of the exported PDF documents; i.e., if **enableAccessibility** is set to **true**, the exported PDF will be created according to the [PDF/UA (ISO standard 14289-1)](https://en.wikipedia.org/wiki/PDF/UA) specification.

The accessibility codebase is part of the _telerikReportViewer.{product version}.js_ file. This file can be found in the **\bin\js** subfolder of the Telerik Reporting installation folder. The product also provides a minified version of the script, which can be used in production environments.

The accessibility script operates using the DOM elements from the [viewer template](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/html5-report-viewer/customizing/styling-and-appearance/templates-overview), so if you have modified the template, you will probably need to apply changes to the accessibility part of the script as well.

The accessibility script captures the keyboard events to provide shortcut key access to the viewer areas. It is possible that some of these shortcuts interfere with the default browser behavior. In this case, the key mappings can be changed through the [accessibilityKeyMap(keyMap)](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/html5-report-viewer/api-reference/reportviewer/methods#accessibilitykeymap) method or by editing the _telerikReportViewer.{product version}.js_ file manually.

The accessibility script supports localization. You can modify its message and label strings, following the procedure described in the article [Localization](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/html5-report-viewer/customizing/localization).

> Please note that all the dynamically provided markup, added when the accessibility is enabled, might result in a small performance penalty, especially on machines with outdated hardware. For the best experience, we recommend enabling the accessibility features conditionally according to your users' needs.

## Supported accessibility features in HTML5-based viewers

Our HTML5-based report viewers support the following important accessibility features:

| Accessibility feature | Description |
| -------------------------------------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Comprehensive keyboard support**                             | Includes navigation between and into report viewer areas (menu, parameters, document map, contents) using shortcut keys, TAB, or arrow keys where possible. The menu commands and expandable menu items are toggled on ENTER. The same key mapping is applied to the document map and parameters areas. The default shortcut keys for navigation between the viewer areas are:<ul><li>**Ctrl+Alt+M** - menu area. Use **Tab** to focus the first item in the menu, and then the **right/left arrow** keys to navigate between them.</li><li>**Ctrl+Alt+P** - parameters area (if visible). To navigate to the parameters area split bar, press **Shift + Tab** or **Tab** based on the parameters area position.</li><li>**Ctrl+Alt+D** - document map area (if visible). To navigate the document map area split bar, press **Shift + Tab** or **Tab** based on the document map area position.</li><li>**Ctrl+Alt+C** - report viewer contents area (the report currently rendered in the viewer). If needed, the default key mapping can be changed using the report viewer's API method [accessibilityKeyMap(keyMap)](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/html5-report-viewer/api-reference/reportviewer/methods#accessibilitykeymap).</li></ul> |
| **Dynamically generated descriptions for report viewer areas** | The report viewer areas provide additional textual details that reflect the currently presented information. This applies to the state of the menu buttons (enabled, disabled, expandable, etc.), the parameters state and their selected values, the currently selected node from the document map, and the rendered report. This information refreshes dynamically with every change that occurs in the viewer - for example, when a new page is loaded or when an exception is thrown while processing the report.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
| **Textual description to non-textual items**                 | In a rendered report, all graphic items like images, maps and charts provide additional information about their contents. Tables and crosstabs provide such information about the currently focused cell, marking the current row, column, and value. These details are visible and recognizable by the most popular screen readers to help users with visual disabilities better understand the presented report. A comprehensive list of the supported report item features can be found in the next section.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## Supported accessibility features in HTML5-rendered report contents

All the report items have a property called [AccessibleDescription](/reporting/api/Telerik.Reporting.ReportItemBase#Telerik_Reporting_ReportItemBase_AccessibleDescription). The property value is an expression, and it determines what will be the accessibility label when the report is rendered. Its value is set as an [alternate text](https://www.w3schools.com/tags/att_img_alt.asp) for images in **PictureBox** items and as an accessible label for the other elements. According to [ARIA specifications](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA), the attribute that should be used in scenarios where no text labeling element is available is [aria-label](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Attributes/aria-label).

The value of **aria-label** attribute is created using the following pattern: `{type} {additional information} {description} `:

- **{type}** is a placeholder that contains the type name of the currently rendered element - "Details section", "Text box", "Table", etc. The report item names are localizable and can be substituted with any appropriate strings, even with empty values, if there is no need to include the report item name in the label.
- **{additional information}** is intended to give some meaningful information about the context where the current item is in, or about its additional properties. The cases where it is most useful are:
  - if the current item has some interactive action set, this token will contain the type of the action.
  - if the current item is **Table** or **Crosstab** and **paged** HTML rendering is used, the token will contain information about the row and column count.
  - if the current item is nested in a **Table** or **Crosstab** and **paged** HTML rendering is used, the token will contain information about the current cell's row and column zero-based index. Additionally, if the cell is used as a header, this information will be included in the label as well.
  - if the current item is a **CheckBox**, the token will contain information about the current checkbox status (checked/unchecked).

- **{description}** provides relevant information about the current item's contents. Its value is evaluated using the item's _AccessibleDescription_ property and, if it is empty, falls back to the item's _Value_ or _Text_ property, whichever is available.

For example, if a report contains a **TextBox** with `Value = "Sorts by Category"`, that performs a sorting action and is nested in a table's first (header) row and third column, the generated _aria-label_ value in **paged** HTML rendering will be: _Text box. Performs a sorting action. Column header. Column 2 Row 0. Sorts by Category._

> The additional information stored in the **aria-label** attribute of Table/Crosstab items and items semantically related to them is "shortened" when the HTML5 **interactive** rendering is used. This is done to avoid redundancy because the [ARIA Table pattern](https://www.w3.org/WAI/ARIA/apg/patterns/table/) has been implemented for the **interactive** HTML rendering.

As of Telerik Reporting version **R1 2023 SP1**, all report items have an additional property called [AccessibleRole](/reporting/api/Telerik.Reporting.ReportItemBase#Telerik_Reporting_ReportItemBase_AccessibleRole). The property value is an expression, and it determines the HTML **role** attribute of each report item. _Currently, when no explicit value is provided, an appropriate placeholder will be calculated only for Table/Crosstab items_. In addition, the [ARIA Table pattern](https://www.w3.org/WAI/ARIA/apg/patterns/table/) has been implemented for Table/Crosstab items using [ARIA Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles).

> It is important to remember that, currently, the [ARIA Table pattern](https://www.w3.org/WAI/ARIA/apg/patterns/table/) is implemented only when the **HTML5 Interactive** _(not paged)_ rendering is used. Thus, when a report is displayed with **paged** HTML, no [ARIA Roles](https://developer.mozilla.org/en-US/docs/Web/Accessibility/ARIA/Roles) will be added, and instead additional information will be shown in the **aria-labels** of Table/Crosstab items and their relatives, as described in the bullet points above.

## Heading Levels in Report Content

With accessibility enabled, set `AccessibleRole` on a `TextBox` or `HtmlTextBox` to identify a heading in HTML5 and PDF output. Both interactive and paged HTML5 output support the following values:

| Role value | HTML role | HTML level | PDF tag |
| --- | --- | --- | --- |
| `heading` or `heading1` | `heading` | `aria-level="1"` | `/H1` |
| `heading2` | `heading` | `aria-level="2"` | `/H2` |
| `heading3` | `heading` | `aria-level="3"` | `/H3` |
| `heading4` | `heading` | `aria-level="4"` | `/H4` |
| `heading5` | `heading` | `aria-level="5"` | `/H5` |
| `heading6` | `heading` | `aria-level="6"` | `/H6` |

Matching uses an ordinal, case-insensitive comparison. For example, `HeAdInG2` identifies a level-two heading. Do not add leading or trailing whitespace. Values such as `heading0` and `heading7` are not heading aliases.

The renderer emits `role="heading"` with the corresponding `aria-level`, not `role="heading2"`. Other explicit role values retain their existing behavior. Use valid ARIA roles when you provide a value outside this heading contract.

In interactive HTML5 output, a heading text box can also be a table cell. The text box keeps `role="heading"` and its `aria-level`. Telerik Reporting adds a separate element with the `cell`, `rowheader`, or `columnheader` role, and that element owns the heading through `aria-owns`. The table row ownership and header relationships remain intact.

Choose heading levels that reflect the document hierarchy. Start with a level-one heading and do not skip levels. For example, do not follow `heading1` with `heading3`. The renderer does not infer levels from text styles or validate the hierarchy. These aliases do not add native heading-level metadata to XAML or Windows Forms output.

For PDF-specific behavior, see [Accessible Headings in PDF Output](slug:telerikreporting/designing-reports/rendering-and-paging/design-considerations-for-report-rendering/pdf-rendering-design-considerations#accessible-headings).

## Known issues

Most of the currently known issues are due to the fact that the widely used screen readers behave differently with different browsers. Additionally, the most common browsers support accessible content to a various extent. The following table shows the known issues by browser and screen reader (where applicable):

| Browser         | Screen reader | Description                                                 |
| --------------- | ------------- | ----------------------------------------------------------- |
| Firefox 55.0.3+ | -             | **Export** menu item cannot be toggled through keyboard.    |
| Chrome          | JAWS          | After exporting a document, JAWS stops reading the content. |
| Chrome          | JAWS          | Page number editor text is not read.                        |
| Chrome          | JAWS          | Document map items are not read.                            |
| Chrome          | JAWS          | Toggle visibility actions are not executed.                 |
| Edge            | Narrator      | Document map items are not read.                            |

Note that software vendors consistently upgrade and improve their products, so any of the above issues can be fixed by a third-party program update.

## See Also

- [PDF Rendering](slug:telerikreporting/designing-reports/rendering-and-paging/design-considerations-for-report-rendering/pdf-rendering-design-considerations)
- [Excluding Report Items from the Accessibility Tree](slug:telerikreporting/designing-reports/exclude-report-items-from-accessibility-tree)
