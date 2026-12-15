---
layout: default
title: Privacy Policy
permalink: /privacy/
---

# Privacy Policy: Formula Auditor for Google Sheets

Last updated: 2026-12-15

Formula Auditor for Google Sheets ("the add-on") is published by Cuong Nong ("we", "us").
This policy explains what the add-on does with your data. The short version: it works only inside the
spreadsheet you open, and it sends nothing to us or to any third party.

## 1. What the add-on accesses

The add-on requests two Google OAuth scopes:

| Scope | Why |
|---|---|
| `https://www.googleapis.com/auth/spreadsheets.currentonly` | Read formulas, named ranges and display values of the spreadsheet where you opened the add-on, so it can trace precedents and dependents, find issues, and select or highlight cells. It cannot open any other file. |
| `https://www.googleapis.com/auth/script.container.ui` | Show the sidebar, the dependency graph dialog and the add-on menu inside Google Sheets. |

The add-on reads only the spreadsheet in which you use it. It does not access your Drive, Gmail,
contacts, calendar or any other Google data.

## 2. What the add-on does with that data

- Formulas and values are processed **inside Google's Apps Script runtime**, in your Google account's session, to produce the trace, graph, issue list and audit report.
- **Audit report:** when you choose "Build audit report", the add-on writes a new sheet into your spreadsheet. That sheet belongs to you and stays in your file.
- **Temporary cache:** to make repeat traces fast, the add-on stores parsed formula data in Apps Script's CacheService, scoped to the spreadsheet. Entries expire automatically (at most 6 hours) or when the sheet changes. They are held by Google, not by us.
- **Watch Window:** the list of cells you pin is stored in Apps Script's per-user properties (PropertiesService), tied to your Google account. You can remove pins at any time in the sidebar.

## 3. What we do not do

- We do **not** collect, receive, store or have access to your spreadsheet contents, formulas, names, or any personal information.
- We do **not** transmit data to any external server. The add-on makes no network requests of its own and has no backend.
- We do **not** use analytics, advertising, tracking or third-party SDKs.
- We do **not** sell, share, rent or transfer user data to anyone, and we do not use it to train AI or machine-learning models.
- No human at our side reads your data.

## 4. Google API Services User Data Policy

The add-on's use and transfer of information received from Google APIs adheres to the
[Google API Services User Data Policy](https://developers.google.com/terms/api-services-user-data-policy),
including the Limited Use requirements.

## 5. Retention and deletion

We hold no copy of your data, so there is nothing for us to delete. Data the add-on leaves in your own
account can be removed by you:
- Delete the audit report sheet in your spreadsheet.
- Remove Watch Window pins in the sidebar.
- Cached data expires on its own within 6 hours.
- Uninstall the add-on at any time from Google Workspace Marketplace (Extensions > Add-ons > Manage add-ons). You can also revoke access at https://myaccount.google.com/permissions.

## 6. Children

The add-on is not directed to children under 13 and we do not knowingly collect information from them.

## 7. Changes to this policy

If we change this policy, we will update the date above and publish the new version at this URL.
Material changes will be noted in the add-on's Marketplace listing.

## 8. Contact

Questions about this policy: nongcuong1001@gmail.com
