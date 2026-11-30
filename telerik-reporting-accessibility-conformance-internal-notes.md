---
title: Telerik Reporting ACR Internal Review Notes
page_title: Telerik Reporting ACR Internal Review Notes
description: "Internal review status, validation actions, and open investigations for the draft Telerik Reporting Accessibility Conformance Report."
slug: telerik-reporting-accessibility-conformance-internal-notes
published: false
---

# Telerik Reporting ACR Internal Review Notes

This file tracks the review work for the draft [Telerik Reporting Accessibility Conformance](slug:telerik-reporting-accessibility-conformance) report (ACR).
It contains review statuses, earlier draft responses, investigation notes, and the actions that remain before publication.

> warning This file is internal. Do not publish it, and do not commit it to a public repository. Raw test records do not have to be public either.

## Draft Status

The ACR is a draft, not a completed report. Publication requires completion of the remaining assessments and internal approval.

The following facts describe the current draft:

- The **Report Date** (November 2, 2026) identifies the draft revision, not a publication date. Set the publication date after internal approval.
- The draft follows the [ITI VPAT® 2.5Rev International template](https://www.itic.org/dotAsset/2434a080-87fe-4db1-815e-1e032bf7ac09.docx).
- The PDF evidence comes from the November 30, 2026 pre-release export of 10 report definitions, checked with PAC 24.4.2.0 and veraPDF 1.30.4. No PDF-reader session is part of that evidence. The earlier draft used nine PDF exports from build 20.2.26.1007 and PAC reports from October 26, 2026.
- The draft converted earlier ratings with insufficient justification to a pending status. The [Pending Criterion Responses](#pending-criterion-responses) section lists the earlier responses.
- The contact information identifies the general Progress company contact, not a dedicated accessibility contact. Confirm whether a dedicated accessibility contact exists before publication.

## Review Statuses

The ACR uses **Pending assessment** for every criterion without a final result. Pending assessment is a draft review status, not a VPAT® conformance term.

The review distinguishes two cases internally:

- **Pending assessment**—criterion-specific results are missing.
- **Pending validation**—an earlier draft rating exists, but its justification needs confirmation.

Replace each pending status with an evidence-based conformance response before publication. ITI permits **Not Evaluated** only for WCAG Level AAA criteria, which the ACR excludes.

## Evaluated Version and Later Product Changes

The ACR will be published with the release after 2026 Q4 (20.3.26.1125). That release is expected to include the following PDF changes:

- REP-2352 (PR telerik/reporting#7074) maps the `heading` and `heading1` through `heading6` accessible roles of `TextBox` and `HtmlTextBox` items to `H1` through `H6` PDF structure tags. In HTML5 output, the change uses `role="heading"` with `aria-level`, including inside interactive table cells.
- REP-3656 (commit `19284cc944`) places each `Link` structure element inside the element that contains the link text. It also fixes the invalid `Link` child of `TOC`.

On November 30, 2026, REP-3656 was on the `hotfix` branch after the 20.3.26.1125 tag, and REP-2352 existed only on the `todor/REP-2352-pdf-headings-preserved` branch. The public ACR already describes PDF evidence from a pre-release build that contains both changes.

The original viewer evaluation used build 20.2.26.1007. On November 30, 2026, the tester confirmed that the 2026 Q4 changes do not affect the results. The confirmation covered the following changes:

- Faster HTML5 viewer rendering of large reports, and the HTML rendering fix for multiline text.
- The HTML5 viewer initialization fix for Kendo UI 2026.4 and later, and the Kendo UI dependency of 2026.3.811 or later.

Link this confirmation to a dated evidence record.

### Actions at Publication

Before publication, complete the following actions:

1. Confirm that the release contains REP-2352 and REP-3656. If it does not, restore the earlier PDF evidence from the 2026 Q4 draft.
1. Update the **Name of Product/Version**, the **Evaluated product release** row, and the links in **Evaluation Scope** to the published release. Confirm that the other changes of that release do not affect the results.
1. Re-export the 10 reports with the released build, so that the producer metadata matches the covered release. Run PAC and veraPDF again, and update **PDF Export Evidence** if the results differ.
1. Replace the **Telerik Reporting pre-release build** row in the environment table with the released build.
1. Update the **Report Date** and the **Evaluation Date**.
1. Re-check heading semantics in the HTML5 viewers for WCAG 1.3.1 and 2.4.6. The manual web assessment predates REP-2352.

### Pre-Release PDF Export

On November 30, 2026, the 10 report definitions in `C:\GitHubTelerik\ACR\Accessibility Reports` were exported to PDF with a local build of the `todor/REP-2352-pdf-headings-preserved` branch at commit `209e1f93b8`. That branch contains the `hotfix` branch with REP-3656. The export used `EnableAccessibility=true` and the default `ServiceUrl` parameter value. The PDFs are in the `PDF exports (REP-2352 branch)` subfolder. The producer metadata reports the local development version `2.5.8.414`.

The export results show the following:

- All 10 PDFs declare PDF/UA-1 (`pdfuaid:part` 1) and a PDF 1.6 header.
- veraPDF 1.30.4 with the PDF/UA-1 profile reports 106 passed rules and 0 failed checks for each PDF.
- In every PDF, the first heading is `H1`, and no heading level is skipped. The Matterhorn 14-002 and 14-003 conditions do not occur.
- Headings are children of `Document` or `Sect`. Each `Link` element is a child of `H1`, `P`, or `TOCI`. No `Link` element is a sibling of `Document` or has whitespace-only `ActualText`.
- All 407 `Figure` elements have alternative text.
- The PDF exported from `Product Line Sales.trdx` contains one `Figure`, for the graph that is not ignored. The `graph1` graph, which uses `AccessibleRoles.Ignored`, is omitted.

On November 30, 2026, the tester checked the exported files in PAC 24.4.2.0. PAC reports zero failed checks and no structure element or structure tree warnings. The remaining warnings are a few warned checks in the Distinguishable category. The tester attributes them to text colors that the report authors chose. Seven of the 10 definitions use colors such as `#989898` (2.89:1), `#B1A152` (2.60:1), and `#EC391B` (4.06:1) on white, which supports that attribution. Record the warning count for each PDF and the flagged objects in a dated evidence record.

veraPDF does not replace PAC. veraPDF checks only the machine-verifiable PDF/UA-1 conditions, and it does not report the PAC warnings or the PAC screen reader preview.
## Evidence Traceability

The following notes describe gaps in the recorded evidence:

- The environment table lists only the latest recorded version of each component. The draft does not assign those versions retroactively to earlier observations.
- Some source-built and user-confirmed viewer results do not identify a Reporting build, browser build, or Windows update revision.
- The archived sessions do not record a consistent Windows update build revision.
- Later NVDA confirmations identify NVDA 2026.2 but do not specify the runtime build for every session.
- The earlier draft recorded `pypdf` 6.20.1 for earlier PDF inspections. The November 2, 2026 inspection used 6.21.4.
- Earlier Lighthouse findings for WCAG 2.5.3 and host viewport metadata for WCAG 1.4.4 are historical. The later manual assessments supersede them for the viewer rating.
- Earlier findings about host-page theme selectors and host language are outside the viewer rating.

Link each criterion response to a dated evidence record. Reconcile earlier automated findings with later manual conclusions.

## PDF Investigations

The following sections record the PDF observations of the earlier draft and their current status.

### Link Structure Elements

Resolved by the pre-release export. The nine original exports from build 20.2.26.1007 contained 68 `Link` structure elements in four PDFs. They were siblings of the `Document` element and had whitespace-only `ActualText`. Their count in each PDF matched its PAC structure tree warning count. REP-3656 corrects that structure, and the pre-release PAC run reports no structure warnings.

### Source and Export Mismatch

Resolved by the pre-release export. In the original export, the PDF from `Product Line Sales.trdx` contained the description of `graph1`, although the definition sets `graph1` to `AccessibleRoles.Ignored`. The pre-release export from the current definition omits `graph1`. The original PDFs were not exported from the current definitions.
### PDF Version and 504.2.2 Applicability

Section 508 criterion 504.2.2 applies when a product exports PDF 1.7 or later. The supplied PDFs have PDF 1.6 headers and no catalog version override. Confirm whether 504.2.2 applies to the evaluated export.

## Pending Criterion Responses

The following table lists each criterion with a pending status, the earlier draft response, and the action that resolves it:

| Criterion | Earlier draft response | Required action |
| --- | --- | --- |
| WCAG 3.1.1 Language of Page and EN 9.3.1.1 | Does Not Support | The viewers do not declare their own interface language. A correct language inherited from the host page can satisfy the criterion. Check the language that assistive technology receives in the evaluated configuration. |
| Section 508 502.3.2 Modification of Object Information | None | Record whether assistive technology can modify user-settable states and properties in each native viewer. |
| Section 508 502.3.3 and EN 11.5.2.6 Row, Column, and Headers | None | Verify programmatic exposure of rows, columns, and headers in native-viewer structures. Web results do not establish this result. |
| Section 508 502.3.4 and EN 11.5.2.7 Values | None | Verify programmatic exposure of current, minimum, and maximum values. |
| Section 508 502.3.5 and EN 11.5.2.17 Modification of Values | None | Verify that assistive technology can modify user-settable values. |
| Section 508 502.3.6 and EN 11.5.2.8 Label Relationships | None | Verify programmatic exposure of relationships between labels and components. |
| Section 508 502.3.7 and EN 11.5.2.9 Hierarchical Relationships | None | Verify programmatic exposure of parent-child relationships between components. |
| Section 508 502.3.8 and EN 11.5.2.10 Text | None | NVDA reads embedded desktop report links and actions. Verify the remaining text, attribute, and boundary requirements. |
| Section 508 502.3.9 Modification of Text | None | Determine whether the viewers contain editable text, and verify programmatic modification where it applies. |
| Section 508 502.3.10 and EN 11.5.2.11 List of Actions | None | Verify programmatic availability of the actions of each component. |
| Section 508 502.3.11 and EN 11.5.2.12 Actions on Objects | None | Verify that assistive technology can execute the available component actions. |
| Section 508 502.3.12 and EN 11.5.2.13 Focus Cursor | Supports, based on focus observations | Confirm programmatic tracking of focus, text insertion point, and selection attributes, not only visible focus. |
| Section 508 502.3.13 and EN 11.5.2.14 Modification of Focus Cursor | Supports, based on focus movement | Confirm that assistive technology can modify focus, text insertion point, and selection attributes. |
| Section 508 502.3.14 and EN 11.5.2.15 Event Notification | None | Verify that interaction events and component changes reach assistive technology. |
| EN 11.5.2.16 Modifications of States and Properties | None | Verify that assistive technology can modify user-settable states and properties. |
| EN 11.5.2.2 Platform Accessibility Service Support for Assistive Technologies | None | Confirm applicability within the native-viewer and platform boundary. |
| EN 11.5.2.3 Use of Accessibility Services | None | Verify how each native viewer uses the documented platform accessibility services. |
| EN 11.1 through 11.4 | None | Complete a criterion-level assessment for each native viewer. Do not copy web results into native-software responses. |
| Section 508 504.2 Content Creation or Editing and EN 11.8.2 | Not Applicable | The viewers do not provide report design. Confirm whether the export workflows invoke authoring-tool requirements. |
| Section 508 504.2.1, EN 5.4, and EN 11.8.3 Preservation of Accessibility Information | Partially Supports | The earlier response did not identify verified information loss. The pre-release export resolves the source and export mismatch and preserves descriptions, heading roles, and ignored items. Complete PDF-reader checks before you assign a response. |
| Section 508 504.2.2 PDF Export | None | The pre-release PAC run records zero failed checks and only author-color Distinguishable warnings. Complete semantic and PDF-reader checks, confirm applicability, and repeat the checks with the released build. The Distinguishable warnings do not block a Supports response. Refer to [Pre-Release PDF Export](#pre-release-pdf-export). |
| Section 508 504.3 Prompts | Does Not Support | The viewer export workflow does not prompt users to supply missing accessibility information. Confirm authoring-tool applicability before you assign a response. |
| EN 11.8.4 Repair Assistance | Not Applicable | The viewers are not report-design or repair tools. Confirm applicability to the export workflows. |

EN 4.2.11 Privacy is resolved as Supports. The earlier draft recorded Does Not Support. On November 30, 2026, the tester confirmed that screen readers announce the content that is visible on the screen and the accessibility information that the report author sets, such as `AccessibleDescription`. The product exposes no other hidden information. The content of the accessibility fields is the responsibility of the report author. Link this confirmation to a dated evidence record.

## Remaining Work Before Publication

The following table lists the work that remains before publication:

| Item | Affected content | Required action |
| --- | --- | --- |
| Publication metadata | Report Date and Notes | Set the publication date after internal approval. Remove the draft wording and set `published: true`. |
| Covered release | Name of Product/Version, Evaluation Scope, and the environment table | Complete the [actions at publication](#actions-at-publication). |
| Final assessment scope | Product Description, Notes, and standards coverage | Identify every assessed web and desktop viewer and its configuration. Confirm the scope of report content, exports, designers, documentation, and support services. Identify related reports for separately assessed surfaces. |
| Documentation and support services | Section 508 Chapter 6 and EN Clause 12 | Assess these requirements, or identify the separate reports that cover them. The exclusion does not establish that the requirements are irrelevant. |
| Native-viewer criterion coverage | Section 508 501.1, 502.2.2, and 503.2; EN 11.1 through 11.4, 11.6.2, and 11.7 | Supply criterion-level WinForms and WPF assessments, including platform features and preferences. |
| Accessibility services | Section 508 502.3.1 through 502.3.14; EN 11.5.2.1 through 11.5.2.17 | Complete the pending rows. Link known name exceptions, such as the unnamed WPF zoom combobox, to reproducible observations. |
| Effective interface language | WCAG 3.1.1 and EN 9.3.1.1 | Complete the action in the pending responses table. |
| Authoring-tool applicability | Section 508 504; EN 11.8 | Determine which authoring requirements apply to the viewer export workflows, without extending the report to excluded designers. |
| PDF and other export results | PDF Export Evidence; Section 508 504.2.1 and 504.2.2; EN 5.4, 10, and 11.8.3 | Record the per-file PAC warning counts and flagged objects. Complete the PDF-reader checks. Re-export with the released build, as described in [Actions at Publication](#actions-at-publication). Assess other formats that remain in scope. |
| Evidence traceability | All criterion responses and the environment table | Record the source revisions, parameters, and effective export settings of the released-build PDF export. Close the gaps in [Evidence Traceability](#evidence-traceability). |
| Accessible final report | Published HTML or distributed document | Validate headings, table semantics, links, keyboard access, and assistive-technology reading in the final format. |

## See Also

- [Telerik Reporting Accessibility Conformance](slug:telerik-reporting-accessibility-conformance)
- [ITI VPAT and Accessibility Conformance Reports](https://www.itic.org/policy/accessibility/vpat)
- [Matterhorn Protocol](https://pdfa.org/resource/the-matterhorn-protocol/)
