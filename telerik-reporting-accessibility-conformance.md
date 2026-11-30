---
title: Telerik Reporting Accessibility Conformance
page_title: Telerik Reporting Accessibility Conformance Report (ACR)
description: "Draft Accessibility Conformance Report for Telerik Reporting viewers, with evaluation methods, PDF export evidence, and WCAG, Section 508, and EN 301 549 criterion responses."
slug: telerik-reporting-accessibility-conformance
tags: accessibility, ACR, VPAT, WCAG, Section 508, EN 301 549, PDF/UA
published: false
position: 1
reportingArea: General
---

# Telerik Reporting Accessibility Conformance

## Progress Accessibility Conformance Report

**International Edition**

Based on VPAT® Version 2.5Rev (April 2025).

**Name of Product/Version:** Telerik Reporting [2026 Q4 (20.3.26.1125)](https://www.telerik.com/support/whats-new/reporting/release-history/progress-telerik-reporting-2026-q4-(20-3-26-1125))

**Report Date:** November 2, 2026 (draft)

**Evaluation Date:** October 30, 2026

**Contact Information:** [Progress company contact](https://www.progress.com/company/contact).
Global headquarters telephone: [+1-781-280-4000](tel:+1-781-280-4000).

**Product Description:** Telerik Reporting is a .NET reporting platform for report design, processing, rendering, export, and delivery.
This report assesses the report viewer interfaces. PDF exports appear as supplementary output evidence.

**Notes:** This report is a draft Accessibility Conformance Report (ACR). ITI does not review, approve, or certify ACRs.
The results combine source review, manual evaluation, assistive-technology checks, browser audits, contrast analysis, and PDF inspection.
The report follows the [ITI VPAT® 2.5Rev International template](https://www.itic.org/dotAsset/2434a080-87fe-4db1-815e-1e032bf7ac09.docx).

## Evaluation Scope

This report applies to Telerik Reporting [2026 Q4 (20.3.26.1125)](https://www.telerik.com/support/whats-new/reporting/release-history/progress-telerik-reporting-2026-q4-(20-3-26-1125)) and to the scope that this section describes. Later product versions can produce different results.

The assessment covers the following surfaces:

- The web report viewers, evaluated in the HTML5 configuration with the Kendo Default theme and the Ocean Blue A11y swatch.
- The WinForms and WPF report viewers, for keyboard, focus, and screen-reader reading results.
- Ten sample PDF exports, as supplementary output evidence.

The assessment excludes the following components:

- Report-authoring tools, including the Web Report Designer and the desktop report designers.
- Authoring templates.
- Host-application pages.
- Product documentation and support services.

The following rules apply to every criterion response:

- Manual web results apply to the web viewers. They do not apply to the WinForms and WPF viewers or to PDF exports.
- Contrast results exclude colors that report authors choose. The viewers and the PDF exports render those colors as designed.
- Automated browser and contrast checks support the manual evaluation but do not replace it.
- PDF checks do not replace semantic review or screen-reader testing.
- A viewer-scope exclusion or Not Applicable response does not exempt host pages, authoring tools, or exported documents from their own requirements.
- Report design, host applications, configuration, and third-party components can change the results.

## General Conformance Statements

Telerik Reporting contains accessibility features in its processing engine, renderers, viewers, and designers. Each surface has its own accessibility behavior and configuration.

The following table summarizes the results for each product surface:

| Product surface | Summary of results |
| --- | --- |
| HTML report output | Manual review and NVDA checks support report reading and text alternatives. Some report structures, reading sequences, links, and authored colors have limitations. |
| PDF report output | PAC records zero failed checks for all 10 sample PDFs. The only warned checks are in the Distinguishable category and come from authored colors. The PDFs contain tags, heading tags, document titles, language metadata, and alternative descriptions. |
| XAML and document output | Implementation review is available. Format-specific runtime validation is not complete. |
| Web report viewers | Manual keyboard, focus, and criterion assessments support the recorded results. Contrast and programmatic-name exceptions remain. |
| WinForms and WPF viewers | Keyboard and focus operation is supported. NVDA reads embedded report links and actions. Some accessible-name exceptions remain. |
| Web Report Designer | Outside the scope of this report. |

## Evaluation Methods Used

The following table lists the tools and methods, and the results that each one supports:

| Tool or method | Scope | Summary of results |
| --- | --- | --- |
| Source, documentation, and test review | Reporting components, viewer guides, and existing tests | Identifies accessibility features and known implementation limits. |
| Manual keyboard and focus assessment | Web, WinForms, and WPF viewers | Supports keyboard operation, focus order, focus visibility, and focus movement in the assessed workflows. |
| NVDA screen reader | HTML report output and the WinForms and WPF viewers | Confirms report reading in the web viewers and reading of embedded report links and actions in the desktop viewers. |
| Browser accessibility-tree inspection | Web viewer interfaces and report output | Identifies semantic, accessible-name, and ARIA exceptions. |
| Google Lighthouse | Web viewer and report pages | Supports the target-size result and contributes evidence about programmatic names and ARIA. |
| WAVE Evaluation Tool | Web viewer and report output | Reports no viewer text-contrast alerts and identifies accessibility markup. Authored report content retains contrast exceptions. |
| Colour Contrast Analyser | Web viewer and authored report content | Supports active viewer text contrast. Some non-text viewer indicators and report content retain contrast exceptions. |
| WCAG Color contrast checker | Web viewer and authored report content | Corroborates the sampled contrast results. Automatic results are incomplete for some color formats and can misread SVG text. |
| PDF Accessibility Checker (PAC), veraPDF, and PDF structure inspection | 10 PDF exports | Record zero failed checks. PAC warns only about authored colors in the Distinguishable category. Confirms document metadata, tags, and heading structure. |
| Windows UI Automation inspection | WinForms and WPF viewers | Confirms accessible information for some controls and identifies accessible-name exceptions. |
| Manual criterion assessment | Web viewers and selected desktop and export workflows | Provides the results in the WCAG, Section 508, and EN 301 549 tables. |

## Test Environment

The following table lists the component versions that the evaluation used:

| Component or method | Version | Use |
| --- | --- | --- |
| Telerik Reporting | 2026 Q4 (20.3.26.1125) | Evaluated product release. |
| Telerik Reporting pre-release build | Includes the PDF heading tags and the corrected `Link` structure | PDF exports. |
| Google Chrome | 156.0.8078.48 | Lighthouse, WAVE, Colour Contrast Analyser, and WCAG Color contrast checker evaluations. |
| Microsoft Edge | 155.0.4283.45 | Accessibility-tree capture only. |
| Windows | Windows 11 Enterprise, version 25H2, build 26200 | Operating system for all evaluations. |
| NVDA | 2026.2 | Screen-reader checks. |
| PDF Accessibility Checker (PAC) | 24.4.2.0 | PDF/UA-1 checks of the PDF exports. |
| veraPDF | 1.30.4 | PDF/UA-1 validation of the PDF exports. |
| `pypdf` | 6.21.4 | PDF structure inspection. |
| Google Lighthouse | 13.5.0 | Browser accessibility audits. |
| WAVE Evaluation Tool extension | 3.3.1.0 | Browser accessibility evaluations. |
| Colour Contrast Analyser | 3.5.5 | Manual viewer and report-content contrast checks. |
| WCAG Color contrast checker extension | 3.8.5 | Browser-based contrast checks. |
| Kendo Default theme | 14.5.0, including Ocean Blue A11y | Theme for the browser and contrast evaluations. |
| .NET SDK | 10.0.402 | Host application environment. |
| Node.js | 24.21.0 | Lighthouse test harness. |
| Chrome DevTools accessibility tree | Included with Google Chrome 156.0.8078.48 | Browser accessibility-tree inspection. |
| Windows UI Automation | Included with Windows 11 Enterprise, version 25H2, build 26200 | Desktop viewer inspection. |

## PDF Export Evidence

The evidence includes 10 PDF exports and their associated TRDX report definitions. A pre-release build of Telerik Reporting exported the definitions with `EnableAccessibility` set to `true`. The build includes the PDF heading tags and the corrected `Link` structure. The PDFs contain 61 pages in total.

On November 30, 2026, PAC 24.4.2.0 and veraPDF 1.30.4 checked the exports against PDF/UA-1. The following list summarizes the results:

- PAC records zero failed checks for all 10 PDFs.
- PAC records no structure element or structure tree warnings.
- The only PAC warnings are a few checks in the Distinguishable category. They come from text colors that the report authors chose.
- veraPDF reports 106 passed rules and zero failed checks for each PDF.

The following table lists the structure of each export:

| PDF file | Associated definition | Pages | Heading tags | Link elements |
| --- | --- | --- | --- | --- |
| `BikesSales(Mountain Bikes)[November 2026].pdf` | `Product Line Sales.trdx` | 1 | 2 `H1` | 0 |
| `DashBoard.pdf` | `Dashboard.trdx` | 1 | 8 `H1` | 0 |
| `EmployeeSalesSummary.pdf` | `Employee Sales Summary.trdx` | 2 | 4 `H1` | 2 |
| `HtmlTextBox-link-descriptions-verify.pdf` | `HtmlTextBox-link-descriptions-verify.trdx` | 1 | None | 5 |
| `Invoice.pdf` | `Invoice.trdx` | 3 | 2 `H1` | 0 |
| `ProductCatalog.en.pdf` | `Product Catalog.trdx` | 22 | 21 `H1`, 21 `H2`, 33 `H3` | 23 |
| `ProductSales.pdf` | `Product Sales.trdx` | 1 | 1 `H1` | 0 |
| `ProductTagReport.pdf` | `Product Tag Report.trdx` | 28 | 164 `H1` | 0 |
| `SalesByRegionDashboard.pdf` | `SalesByRegionDashboard.trdx` | 1 | 1 `H1` | 1 |
| `SalesOrderDetails.pdf` | `Sales Order Details.trdx` | 1 | 1 `H1` | 0 |

PAC and veraPDF check only the machine-checkable conditions of PDF/UA-1. Zero failed checks do not establish full PDF/UA, WCAG, or EN 301 549 conformance.

Inspection of the 10 exports shows the following accessibility information:

- A document title that the PDF reader displays, the `en-US` language, and a PDF/UA-1 identification entry.
- Marked content and a structure tree.
- Alternative descriptions for all 407 `Figure` elements, including charts, product photographs, and barcodes.
- Heading tags for the report items with the `heading` and `heading1` through `heading6` accessible roles. In each PDF, the first heading is `H1`, and no heading level is skipped.
- `Link` elements inside the heading, paragraph, or table-of-contents entry that contains the link text.
- No `Figure` element for a report item with the `Ignored` accessible role.

The renderer exports the heading levels that the report author assigns. To keep a valid heading hierarchy, start each report with a level-one heading and do not skip levels.

PDF-reader and screen-reader testing, semantic reading order, and table-header relationships are not part of this evidence. Other export formats are not part of this evidence.

PDF exports keep the text, background, and graphic colors that the report author selects. PAC contrast warnings in the Distinguishable category therefore reflect the report design, not the PDF rendering.

## Accessibility Responsibilities

Telerik Reporting provides accessibility behavior for its viewers, designers, and renderers. The result in a deployed application also depends on the people and technologies that the following table lists:

| Party | Responsibility |
| --- | --- |
| Application developer | Enable the accessibility features of the viewer, and keep the accessible names, labels, and focus behavior when you customize themes, key maps, and templates. Refer to the accessibility articles for the [HTML5-based viewers](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/accessibility), the [WinForms viewer](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/windows-forms-application/accessibility), and the [WPF viewer](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/wpf-application/accessibility). |
| Report author | Provide meaningful text, alternative descriptions through `AccessibleDescription`, and table header rows and columns. Exclude decorative items with the `Ignored` role, as the article on [excluding report items from the accessibility tree](slug:telerikreporting/designing-reports/exclude-report-items-from-accessibility-tree) describes. Select sufficient contrast for text, backgrounds, and essential graphics, because the viewers and the PDF exports render the authored colors. Keep private data out of the accessibility fields, because screen readers announce their content. |
| Deployment | Use supported browser and operating system combinations. |
| Browser, operating system, document viewer, and assistive technology | Support the selected output and interaction model. |
| Third-party controls and libraries | Meet their own accessibility requirements in their supported versions and configuration. |

## Applicable Standards and Guidelines

This report addresses the following standards and levels from the VPAT® 2.5Rev International Edition:

| Standard or guideline | Included |
| --- | --- |
| Web Content Accessibility Guidelines 2.0 | Level A: Yes; Level AA: Yes; Level AAA: No |
| Web Content Accessibility Guidelines 2.1 | Level A: Yes; Level AA: Yes; Level AAA: No |
| Web Content Accessibility Guidelines 2.2 | Level A: Yes; Level AA: Yes; Level AAA: No |
| Revised Section 508 standards, published January 18, 2017, and corrected January 22, 2018 | Yes |
| EN 301 549 v3.2.1 (2021-03) | Yes |

Section 508 incorporates WCAG 2.0 Level A and AA. EN 301 549 v3.2.1 incorporates WCAG 2.1 Level A and AA in its web, document, and software clauses. Neither standard incorporates the criteria that WCAG 2.2 adds.

## WCAG Edition Coverage

The Level A and Level AA tables use WCAG 2.2 as the main index of criteria. WCAG 2.2 retains the WCAG 2.0 and 2.1 success criteria, except 4.1.1 Parsing, which it marks obsolete. Each response applies only to the editions that contain the criterion.

The following table lists the criteria that each edition introduces:

| WCAG edition | Criteria in the review |
| --- | --- |
| WCAG 2.0 | The original Level A and AA criteria. The tables list 4.1.1 Parsing separately. |
| WCAG 2.1 | Seventeen added criteria: 1.3.4, 1.3.5, 1.3.6, 1.4.10 through 1.4.13, 2.1.4, 2.2.6, 2.3.3, 2.5.1 through 2.5.6, and 4.1.3. |
| WCAG 2.2 | Nine added criteria: 2.4.11 through 2.4.13, 2.5.7, 2.5.8, 3.2.6, and 3.3.7 through 3.3.9. |

Level AAA conformance is outside the scope of this report. For more information, refer to the [W3C summary of WCAG 2.1 changes](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-21/) and the [W3C summary of WCAG 2.2 changes](https://www.w3.org/WAI/standards-guidelines/wcag/new-in-22/).

## Conformance Definitions

The following conformance terms use the definitions from the ITI VPAT® 2.5Rev template:

| Term | Definition |
| --- | --- |
| Supports | The functionality of the product has at least one method that meets the criterion without known defects or meets with equivalent facilitation. |
| Partially Supports | Some functionality of the product does not meet the criterion. |
| Does Not Support | The majority of product functionality does not meet the criterion. |
| Not Applicable | The criterion is not relevant to the product. |

In this draft, **Pending assessment** marks a criterion without a final result. Pending assessment is not a VPAT® conformance term.

## WCAG Success Criteria

The following tables list the WCAG responses for the web viewers. The [Evaluation Scope](#evaluation-scope) section describes the rules that apply to every response.

**WCAG 2.0 and 2.1 Criterion Not Included in WCAG 2.2**

| Success criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 4.1.1 Parsing (WCAG 2.0 and 2.1 only) | Supports | The current VPAT® instructions record Supports for WCAG 2.0 and 2.1 following the September 2023 errata. Accessibility-markup exceptions appear under 4.1.2. |

**WCAG 2.2 Level A Success Criteria**

| Success criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 1.1.1 Non-text Content | Supports | Manual assessment confirms text alternatives. Report authors supply roles and descriptions through `AccessibleRole` and `AccessibleDescription`. Viewer controls expose descriptions of their functions. |
| 1.2.1 Audio-only and Video-only (Prerecorded) | Not Applicable | Telerik Reporting does not generate or embed prerecorded audio-only or video-only media. |
| 1.2.2 Captions (Prerecorded) | Not Applicable | Telerik Reporting does not include prerecorded video. |
| 1.2.3 Audio Description or Media Alternative (Prerecorded) | Not Applicable | Telerik Reporting does not include prerecorded video. |
| 1.3.1 Info and Relationships | Partially Supports | The viewer interfaces expose structure and relationships through accessibility markup. In some rendered layouts, report content does not reliably associate table cells with their headers. Interactive and paged HTML use different semantic representations. |
| 1.3.2 Meaningful Sequence | Partially Supports | The viewer interface has a meaningful reading sequence. In complex report layouts, the rendering order can differ from the visual order. |
| 1.3.3 Sensory Characteristics | Supports | Viewer instructions do not rely only on shape, size, sound, orientation, or location. Accessible names, descriptions, and roles identify the actions. |
| 1.4.1 Use of Color | Supports | The viewer interfaces do not use color as the only means to convey information or identify actions. WAVE confirms non-color cues for report actions. Report authors can add labels, patterns, or equivalent data to color-coded content. |
| 1.4.2 Audio Control | Not Applicable | Telerik Reporting does not play audio automatically. |
| 2.1.1 Keyboard | Supports | Users can operate the viewer controls and workflows with the keyboard. Configurable key maps provide access to navigation areas, parameters, report content, and actions. |
| 2.1.2 No Keyboard Trap | Supports | Users can move focus into and out of viewer controls and dialogs with the keyboard. |
| 2.1.4 Character Key Shortcuts | Supports | Viewer shortcuts work without character-key interference, and users can reconfigure them through key maps. |
| 2.2.1 Timing Adjustable | Not Applicable | The viewers impose no time limit on user interaction. Session policies of the host application are outside the viewer scope. |
| 2.2.2 Pause, Stop, Hide | Not Applicable | Telerik Reporting does not include auto-updating, moving, blinking, or scrolling content by default. |
| 2.3.1 Three Flashes or Below Threshold | Not Applicable | Telerik Reporting does not include flashing content by default. |
| 2.4.1 Bypass Blocks | Not Applicable | Blocks that repeat across host pages are outside the viewer scope. Area shortcuts provide direct navigation inside the viewer. |
| 2.4.2 Page Titled | Not Applicable | The embedded viewer does not own the title of the host page. |
| 2.4.3 Focus Order | Supports | Focus moves in a logical order through viewer controls, navigation areas, parameters, and report content. |
| 2.4.4 Link Purpose in Context | Does Not Support | Links in web report content do not expose enough programmatic information for assistive technology to determine their purpose. This result does not apply to the WinForms and WPF viewers, where NVDA reads the embedded links and actions. |
| 2.5.1 Pointer Gestures | Not Applicable | The viewers do not require multipoint or path-based gestures. |
| 2.5.2 Pointer Cancellation | Supports | Viewer actions complete on pointer release, not on the down-event, so users can cancel an interaction. |
| 2.5.3 Label in Name | Supports | Manual assessment of all web viewers confirms that accessible names include the visible labels of the controls and actions. |
| 2.5.4 Motion Actuation | Not Applicable | Telerik Reporting does not use device motion or orientation to trigger functionality. |
| 3.1.1 Language of Page | Pending assessment | The viewers do not declare their own interface language and can inherit the language of the host page. |
| 3.2.1 On Focus | Supports | A control does not cause an unexpected change of context when it receives focus. |
| 3.2.2 On Input | Supports | User input in viewer controls does not cause an unexpected change of context. A refresh of report content is not a change of context. |
| 3.2.6 Consistent Help (2.2 only) | Not Applicable | Help mechanisms that repeat across host pages are outside the viewer scope. |
| 3.3.1 Error Identification | Partially Supports | The viewer identifies error messages and moves focus to the error area. Identification of report and validation errors is not complete. |
| 3.3.2 Labels or Instructions | Partially Supports | Some controls lack labels or accessible names. |
| 3.3.7 Redundant Entry | Not Applicable | The viewer workflows do not require users to re-enter information in the same process. |
| 4.1.2 Name, Role, Value | Partially Supports | Browser audits and interface inspection identify programmatic-name and ARIA exceptions in the web and desktop viewers. NVDA reads the report content in the web viewers and the embedded report links and actions in the desktop viewers. |

**WCAG 2.2 Level AA Success Criteria**

| Success criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 1.2.4 Captions (Live) | Not Applicable | Telerik Reporting does not include live audio or video. |
| 1.2.5 Audio Description (Prerecorded) | Not Applicable | Telerik Reporting does not include prerecorded video. |
| 1.3.4 Orientation | Supports | Users can operate the viewers in portrait and landscape orientation. The page orientation of a report does not restrict the viewer. |
| 1.3.5 Identify Input Purpose | Not Applicable | Viewer fields filter report data and do not collect personal information about the user. |
| 1.4.3 Contrast Minimum | Supports | Active viewer text meets the minimum contrast. WAVE reports no viewer text-contrast alerts, and the contrast tools corroborate the result. |
| 1.4.4 Resize Text | Supports | Users can enlarge text to 200% without loss of content or functionality. Report zoom enlarges the report content separately. |
| 1.4.5 Images of Text | Not Applicable | The viewer interface does not use images of text. |
| 1.4.10 Reflow | Does Not Support | At the reduced viewport of the criterion or at 400% magnification, the viewer requires horizontal and vertical scrolling. Two-dimensional report content can qualify for an exception, but the exception does not cover the entire viewer interface. |
| 1.4.11 Non-text Contrast | Partially Supports | Sampled viewer icons meet the minimum contrast. Focus and selection indicators do not. |
| 1.4.12 Text Spacing | Supports | The required line, paragraph, letter, and word spacing overrides do not cause loss of content or functionality. |
| 1.4.13 Content on Hover or Focus | Supports | Additional content, such as tooltips, is dismissible, hoverable, and persistent. |
| 2.4.5 Multiple Ways | Not Applicable | The embedded viewer is an application interface, not a set of host-site pages. |
| 2.4.6 Headings and Labels | Supports | Headings and labels describe their topics and purposes. Report authors can provide descriptive headings, roles, and descriptions. Heading-level and table-relationship exceptions appear under 1.3.1 and 4.1.2. |
| 2.4.7 Focus Visible | Supports | Viewer controls show a visible keyboard focus indicator. |
| 2.4.11 Focus Not Obscured (Minimum) | Supports | Viewer content does not entirely hide the component that has keyboard focus. |
| 2.5.7 Dragging Movements | Not Applicable | The viewers do not require dragging movements. |
| 2.5.8 Target Size Minimum | Supports | Pointer targets meet the 24-by-24 CSS pixel requirement or an applicable exception. Lighthouse supports the result. Section 508 and EN 301 549 v3.2.1 do not incorporate this criterion. |
| 3.1.2 Language of Parts | Not Applicable | The viewer interface does not contain mixed-language passages. |
| 3.2.3 Consistent Navigation | Not Applicable | Navigation that repeats across host pages is outside the viewer scope. |
| 3.2.4 Consistent Identification | Not Applicable | Identification across host pages is outside the viewer scope. Viewer controls still require accessible names under 4.1.2. |
| 3.3.3 Error Suggestion | Supports | The viewer suggests corrections for detected input errors when a correction is known. Developers can use viewer validation and error events to add report-specific suggestions. |
| 3.3.4 Error Prevention (Legal, Financial, Data) | Not Applicable | Telerik Reporting does not perform legal, financial, or data-deletion transactions. |
| 3.3.8 Accessible Authentication (Minimum) | Not Applicable | Telerik Reporting does not provide an authentication mechanism. |
| 4.1.3 Status Messages | Supports | Assistive technology announces report-generation progress, completion, and search results without moving focus to the message. |

**WCAG Level AAA**

Level AAA conformance is outside the scope of this report.

## Revised Section 508 Report

The WCAG tables provide the web-viewer responses for the WCAG 2.0 Level A and AA criteria that 501.1 incorporates, including 4.1.1.

**Chapter 3: Functional Performance Criteria**

| Criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 302.1 Without Vision | Partially Supports | NVDA reads the report content in the web viewers and the embedded report links and actions in the desktop viewers. Keyboard and focus operation is supported. Accessible-name exceptions appear under WCAG 4.1.2. |
| 302.2 With Limited Vision | Partially Supports | The web viewers support 200% text enlargement and configurable colors. At 400% magnification, the viewer requires two-dimensional scrolling. Focus and selection indicators have contrast exceptions. Refer to WCAG 1.4.4, 1.4.10, and 1.4.11. |
| 302.3 Without Perception of Color | Supports | The viewers do not use color as the only means to convey information, as WCAG 1.4.1 records. |
| 302.4 Without Hearing | Not Applicable | The viewers do not require hearing. |
| 302.5 With Limited Hearing | Not Applicable | The viewers do not require hearing. |
| 302.6 Without Speech | Not Applicable | The viewers do not require speech. |
| 302.7 With Limited Manipulation | Supports | Users can operate the viewers with the keyboard, without a pointing device, multipoint gestures, or dragging. |
| 302.8 With Limited Reach and Strength | Supports | Keyboard operation provides access to the viewer controls without a pointing device. |
| 302.9 With Limited Language, Cognitive, and Learning Abilities | Partially Supports | Some controls have generic or missing names, which affects understanding. |

**Chapter 4: Hardware**

| Criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 402 through 415 Hardware Requirements | Not Applicable | Telerik Reporting is a software product and does not include hardware. |

**Chapter 5: Software**

| Criterion | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 501.1 Scope, Incorporation of WCAG 2.0 AA (web viewers) | Refer to the WCAG tables | Each WCAG 2.0 Level A and AA row provides the response for the web viewers. This reference does not provide responses for the WinForms and WPF viewers. |
| 502.2.1 User Control of Accessibility Features | Not Applicable | The viewers are not platform software or assistive technology. |
| 502.2.2 No Disruption of Accessibility Features | Supports | The web viewers do not disrupt browser and operating system accessibility features, screen readers, or keyboard operation. |
| 502.3.1 Object Information | Partially Supports | Some controls have no accessible name, for example the WPF zoom combo box. |
| 502.3.2 Modification of Object Information | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.3 Row, Column, and Headers | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.4 Values | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.5 Modification of Values | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.6 Label Relationships | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.7 Hierarchical Relationships | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.8 Text | Pending assessment | NVDA reads embedded report links and actions in the desktop viewers. The remaining text requirements are not yet assessed. |
| 502.3.9 Modification of Text | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.10 List of Actions | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.11 Actions on Objects | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.3.12 Focus Cursor | Pending assessment | Visible focus is supported. Programmatic tracking of focus and selection is not yet assessed. |
| 502.3.13 Modification of Focus Cursor | Pending assessment | Keyboard focus movement is supported. Programmatic modification of focus and selection is not yet assessed. |
| 502.3.14 Event Notification | Pending assessment | Not yet assessed for the WinForms and WPF viewers. |
| 502.4 Platform Accessibility Features | Not Applicable | The viewers are applications, not platform software. |
| 503.2 User Preferences | Supports | The web viewers follow browser and platform preferences for color, contrast, font type, font size, and focus cursor. |
| 503.3 Alternative User Interfaces | Not Applicable | Telerik Reporting does not require proprietary assistive technology. |
| 503.4 User Controls for Captions and Audio Description | Not Applicable | Telerik Reporting does not render captions or audio description. |
| 504.2 Content Creation or Editing | Pending assessment | The viewers do not provide report design. Applicability to the export workflows is not yet determined. |
| 504.2.1 Preservation of Information Provided for Accessibility in Format Conversion | Pending assessment | The PDF exports preserve the alternative descriptions, heading roles, and ignored items of the 10 sample definitions. PDF-reader checks are not complete. |
| 504.2.2 PDF Export | Pending assessment | PAC records zero failed checks for the 10 sample PDFs, and veraPDF reports them as PDF/UA-1 compliant. The only PAC warnings come from authored colors. PDF-reader checks are not complete. Refer to [PDF Export Evidence](#pdf-export-evidence). |
| 504.3 Prompts | Pending assessment | The export workflow does not prompt users to supply missing accessibility information. Applicability to the export workflows is not yet determined. |
| 504.4 Templates | Not Applicable | The viewers do not provide report-authoring templates. |

**Chapter 6: Support Documentation and Services**

Documentation and support services are outside the scope of this report. The report provides no responses for 602.2 through 602.4 and 603.2 through 603.3.

## EN 301 549 Report

For web results, each WCAG 2.0 or 2.1 Level A or AA criterion maps to the EN 301 549 clause with the `9.` prefix. For example, WCAG 1.3.1 maps to clause 9.1.3.1 and has the same response. The criteria that WCAG 2.2 adds do not map to EN 301 549 v3.2.1.

**Clause 4: Functional Performance Statements**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 4.2.1 Usage Without Vision | Partially Supports | Refer to Section 508 criterion 302.1. |
| 4.2.2 Usage with Limited Vision | Partially Supports | Refer to Section 508 criterion 302.2. |
| 4.2.3 Usage Without Perception of Color | Supports | Refer to Section 508 criterion 302.3. |
| 4.2.4 Usage Without Hearing | Not Applicable | The viewers have no audio features. |
| 4.2.5 Usage with Limited Hearing | Not Applicable | The viewers have no audio features. |
| 4.2.6 Usage with No or Limited Vocal Capability | Not Applicable | The viewers do not require speech input. |
| 4.2.7 Usage with Limited Manipulation or Strength | Supports | Refer to Section 508 criterion 302.7. |
| 4.2.8 Usage with Limited Reach | Supports | Refer to Section 508 criterion 302.8. |
| 4.2.9 Minimize Photosensitive Seizure Triggers | Not Applicable | The viewers do not include flashing content. |
| 4.2.10 Usage with Limited Cognition, Language, or Learning | Partially Supports | Refer to Section 508 criterion 302.9. |
| 4.2.11 Privacy | Supports | Screen readers announce the content that is visible on the screen and the accessibility information that the report author sets, such as `AccessibleDescription`. The product exposes no other hidden information, such as masked parameter values, so users of accessibility features have the same privacy as other users. Report authors are responsible for keeping private data out of the accessibility fields. |

**Clause 5: Generic Requirements**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 5.1 Closed Functionality | Not Applicable | Telerik Reporting runs on general-purpose operating systems and browsers and is not closed to assistive technology. |
| 5.2 Activation of Accessibility Features | Not Applicable | The operating system, browser, or host application activates platform accessibility features. |
| 5.3 Biometrics | Not Applicable | Telerik Reporting does not require biometric input. |
| 5.4 Preservation of Accessibility Information During Conversion | Pending assessment | Refer to Section 508 criterion 504.2.1. |
| 5.5 Operable Parts | Not Applicable | Telerik Reporting does not include physical operable parts. |
| 5.6 Locking or Toggle Controls | Not Applicable | Telerik Reporting does not include physical locking or toggle controls. |
| 5.7 Key Repeat | Not Applicable | The operating system controls key repeat. |
| 5.8 Double-Strike Key Acceptance | Not Applicable | The operating system controls key debounce. |
| 5.9 Simultaneous User Actions | Not Applicable | The viewers do not require simultaneous actions beyond standard keyboard shortcuts. |

**Clause 6: ICT with Two-Way Voice Communication**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 6.1 through 6.6 | Not Applicable | Telerik Reporting does not provide two-way voice communication. |

**Clause 7: ICT with Video Capabilities**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 7.1 through 7.3 | Not Applicable | Telerik Reporting does not provide video, captions, or audio-description playback. |

**Clause 8: Hardware**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 8.1 through 8.5 | Not Applicable | Telerik Reporting is a software product and does not include hardware. |

**Clause 9: Web**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 9.1 through 9.4 | Refer to the WCAG tables | Apply each WCAG 2.0 and 2.1 Level A and AA response through the `9.` mapping. |
| 9.1.4.3 Contrast (Minimum) | Supports | Refer to WCAG 1.4.3. |
| 9.1.4.11 Non-text Contrast | Partially Supports | Refer to WCAG 1.4.11. |
| 9.2.5.3 Label in Name | Supports | Refer to WCAG 2.5.3. |

**Clause 10: Non-Web Documents**

The non-web document requirements are outside the scope of this report, and the report provides no responses for 10.1 through 10.6. PDF exports are non-web documents. The [PDF Export Evidence](#pdf-export-evidence) section describes the sample exports but does not provide Clause 10 responses.

**Clause 11: Software**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 11.1 through 11.4 (WCAG-derived software requirements) | Pending assessment | Not yet assessed for the WinForms and WPF viewers. The web WCAG responses do not apply to these viewers. |
| 11.5.2.1 Platform Accessibility Service Support for Software That Provides a User Interface | Refer to 11.5.2.5 through 11.5.2.17 | The individual rows provide the responses. |
| 11.5.2.2 Platform Accessibility Service Support for Assistive Technologies | Pending assessment | Not yet assessed. |
| 11.5.2.3 Use of Accessibility Services | Pending assessment | Not yet assessed. |
| 11.5.2.4 Assistive Technology | Not Applicable | The viewers are not assistive technology. |
| 11.5.2.5 Object Information | Partially Supports | Refer to Section 508 criterion 502.3.1. |
| 11.5.2.6 Row, Column, and Headers | Pending assessment | Refer to Section 508 criterion 502.3.3. |
| 11.5.2.7 Values | Pending assessment | Refer to Section 508 criterion 502.3.4. |
| 11.5.2.8 Label Relationships | Pending assessment | Refer to Section 508 criterion 502.3.6. |
| 11.5.2.9 Parent-Child Relationships | Pending assessment | Refer to Section 508 criterion 502.3.7. |
| 11.5.2.10 Text | Pending assessment | Refer to Section 508 criterion 502.3.8. |
| 11.5.2.11 List of Available Actions | Pending assessment | Refer to Section 508 criterion 502.3.10. |
| 11.5.2.12 Execution of Available Actions | Pending assessment | Refer to Section 508 criterion 502.3.11. |
| 11.5.2.13 Tracking of Focus and Selection Attributes | Pending assessment | Refer to Section 508 criterion 502.3.12. |
| 11.5.2.14 Modification of Focus and Selection Attributes | Pending assessment | Refer to Section 508 criterion 502.3.13. |
| 11.5.2.15 Change Notification | Pending assessment | Refer to Section 508 criterion 502.3.14. |
| 11.5.2.16 Modifications of States and Properties | Pending assessment | Refer to Section 508 criterion 502.3.2. |
| 11.5.2.17 Modifications of Values and Text | Pending assessment | Refer to Section 508 criteria 502.3.5 and 502.3.9. |
| 11.6.1 User Control of Accessibility Features | Not Applicable | The operating system, browser, and host application control platform accessibility features. |
| 11.6.2 No Disruption of Accessibility Features | Supports | Refer to Section 508 criterion 502.2.2. |
| 11.7 User Preferences | Partially Supports | The web viewers follow some browser and platform preferences for color, contrast, font size, and focus cursor. Support for measurement units and other platform preferences is not established. |
| 11.8.2 Accessible Content Creation | Pending assessment | Refer to Section 508 criterion 504.2. |
| 11.8.3 Preservation of Accessibility Information in Transformations | Pending assessment | Refer to Section 508 criterion 504.2.1. |
| 11.8.4 Repair Assistance | Pending assessment | The viewers are not report-design or repair tools. Applicability to the export workflows is not yet determined. |
| 11.8.5 Templates | Not Applicable | The viewers do not provide report-authoring templates. |

**Clause 12: Documentation and Support Services**

Documentation and support services are outside the scope of this report. The report provides no responses for 12.1.1, 12.1.2, and 12.2.2 through 12.2.4.

**Clause 13: ICT Providing Relay or Emergency Service Access**

| Clause | Conformance level | Remarks and explanations |
| --- | --- | --- |
| 13.1 through 13.3 | Not Applicable | Telerik Reporting does not provide relay or emergency service access. |

## Legal Disclaimer

This report describes accessibility findings within the stated evaluation scope as of the evaluation date.
It is not legal advice, an independent certification, or an assurance that every deployment complies with applicable accessibility laws or standards.
No express or implied warranty arises from this report.

Product changes, configuration, report design, host applications, and third-party technologies can affect accessibility results.
Customers are responsible for assessing their own applications and reports against their applicable requirements.

The applicable product license and contractual terms govern product use, warranties, and obligations.
This report neither changes those terms nor creates additional contractual commitments.
Product names and trademarks belong to their respective owners.

## See Also

- [Telerik Reporting 2026 Q4 (20.3.26.1125) Release Notes](https://www.telerik.com/support/whats-new/reporting/release-history/progress-telerik-reporting-2026-q4-(20-3-26-1125))
- [Accessibility Overview](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/accessibility)
- [Heading Levels in Report Content](slug:telerikreporting/using-reports-in-applications/display-reports-in-applications/web-application/accessibility#heading-levels-in-report-content)
- [Design Considerations for the PDF Rendering](slug:telerikreporting/designing-reports/rendering-and-paging/design-considerations-for-report-rendering/pdf-rendering-design-considerations)
- [Excluding Report Items from PDF and HTML5 Accessibility Trees](slug:telerikreporting/designing-reports/exclude-report-items-from-accessibility-tree)
- [Generating Accessible PDF Reports](slug:kb-generating-accessible-pdf-reports)
- [WCAG 2.2 Understanding Contrast (Minimum)](https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum.html)
- [WCAG 2.2 Understanding Non-text Contrast](https://www.w3.org/WAI/WCAG22/Understanding/non-text-contrast.html)
- [Google Lighthouse Accessibility Scoring](https://developer.chrome.com/docs/lighthouse/accessibility/scoring)
- [WAVE Help and Evaluation Guidance](https://wave.webaim.org/help)
- [ITI VPAT and Accessibility Conformance Reports](https://www.itic.org/policy/accessibility/vpat)
- [ITI VPAT® 2.5Rev International Template and Instructions](https://www.itic.org/dotAsset/2434a080-87fe-4db1-815e-1e032bf7ac09.docx)
