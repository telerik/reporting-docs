---
title: Standalone Report Designer Preview Throws a Unit Parsing Error with a Comma Decimal Separator
page_title: Fix Unit Parsing Errors in Standalone Report Designer Preview
description: Resolve a unit parsing error in Telerik Reporting Standalone Report Designer preview when a comma decimal separator and full-width docked item are used.
type: troubleshooting
slug: standalone-designer-preview-unit-parse-error-comma-decimal-separator
tags: telerik reporting, standalone report designer, preview, unit parsing, decimal separator, docking
res_type: kb
---

## Environment

| Version | Product | Author | 
| ---- | ---- | ---- | 
| 20.2.26.812 | Telerik Reporting |[Desislava Yordanova](https://www.telerik.com/blogs/author/desislava-yordanova)| 

## Description

The Standalone Report Designer preview throws an exception when a report contains a table or another report item that uses the full width of its container. The problem can occur when Windows uses a culture with a comma as the decimal separator, such as `uk-UA`.

The error includes a message similar to the following:

```text
The numeric portion of 170.01mm cannot be parsed as a unit of type Mm.
The input string '170.01' was not in a correct format.
```

The error can occur even when the report culture is set to `en-US` and the report measurement unit is set to pixels.

## Cause

The preview JSON converter parses unit values with the current culture. A comma-decimal culture cannot parse a dot-decimal value such as `170.01mm`.

The reported scenario also requires one or more items to use the full width of the containing section. For example, an item with `Docking` set to `Top` uses the remaining width of its container.

## Solution

Reduce the width of the affected report item so that it does not use the full width of its container.

1. Select the affected table or report item.
2. Clear its `Docking` setting or set it to `None`.
3. Set the item width to a value slightly smaller than the available width of the containing section.
4. Preview the report again.

The preview should render without the unit parsing exception.

## Notes

Changing the report culture or measurement unit does not address the reported preview condition. The workaround preserves the Windows regional settings and the culture used to format report values.

Formatting a value with the `FormatWithCulture` expression function can help when an expression creates a unit string. It does not configure the internal preview JSON converter to use invariant culture.

## See Also

* [Automatic layout with anchoring and docking]({%slug telerikreporting/designing-reports/report-structure/automatic-layout-(dock-and-anchor)%})
* [Formatting values with text functions]({%slug telerikreporting/designing-reports/connecting-to-data/expressions/expressions-reference/functions/text-functions%})
* [Localizing reports]({%slug telerikreporting/designing-reports/localizing-reports%})
