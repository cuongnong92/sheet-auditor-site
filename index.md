---
layout: default
title: Formula Auditor for Google Sheets
---

# Formula Auditor for Google Sheets

Excel-style formula auditing for Google Sheets: trace precedents and dependents, see a dependency graph,
find broken or circular references, review named ranges, and watch key cells.

## Getting started

1. Install Formula Auditor from Google Workspace Marketplace.
2. Open a spreadsheet and choose **Extensions > Formula Auditor > Open Formula Auditor**.
3. Select a cell, pick **Precedents** or **Dependents**, and press **Trace**.
4. Use **Scan** for the audit report, **Issues** for problems, **Names** for named ranges, **Watch** to pin cells.

## Support

- Report a bug or request a feature: [GitHub Issues](https://github.com/cuongnong92/sheet-auditor-site/issues)
- Email: [nongcuong1001@gmail.com](mailto:nongcuong1001@gmail.com)

## Known limitations

Google Sheets has no API for precedents, so the add-on reads formula text. References built at run time
(such as `INDIRECT(A1&"!B2")`) are flagged as dynamic and not followed. Uses of names in data validation,
conditional formatting or charts are not counted.

## Legal

- [Privacy Policy](privacy/)
- [Terms of Service](terms/)

Developer: Cuong Nong
