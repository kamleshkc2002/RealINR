# Privacy and data handling

_Last reviewed: 30 December 2026_

## Scope

REALINR is a browser-based estimation workspace hosted as a static GitHub Pages site. It does not provide user accounts or a first-party application database for workspace records. This document describes the current implementation reviewed on the date above. It is an explanatory product notice, not legal advice or a claim that every browser, extension, hosting or third-party configuration behaves identically.

## Data stored in the browser

The application uses browser `localStorage` for workspace information, including:

- Invoice tracker entries: client names, invoice references, amounts, currencies, due dates and payment status.
- Saved calculation snapshots: invoice amount, currency, selected method and estimated net amount.
- Editable provider fee assumptions and GST/tax scenario settings.
- Display theme preference.
- A visit timestamp used to classify a visit as first-observed or returning within 90 days.
- Settings and saved inputs used by supplementary workspace tools.

This is storage in the current browser profile on the current device. It is not encrypted account storage, cloud backup or cross-device synchronisation. Anyone with access to the same unlocked browser profile may be able to view or use saved site data. Clearing site data, changing browser profiles or changing devices can make these records unavailable.

## External services and network requests

- **Frankfurter:** the application requests current and historical reference exchange-rate data. Requests identify the currency or currencies and date range needed by the selected feature. Frankfurter receives ordinary request metadata such as IP address, request time and technical request headers. Invoice/client fields are not intentionally included in rate requests.
- **Google Analytics 4:** the main workspace loads GA4 and sends custom feature-usage and interface events. Parameters may include currency codes, rate-source category, provider count, report type, tool name, theme choice and a coarse first-observed/returning visit label.
- **Google Fonts:** the main workspace loads fonts from Google Fonts, which receives ordinary browser request metadata.
- **GitHub Pages:** site and static-asset requests are handled by the hosting provider, which may process standard server and security logs.

The main workspace loads Google Analytics without an in-page consent control. Analytics settings, retention, regional controls and applicable consent configuration should be reviewed in the relevant Google account and deployment settings. This repository does not establish a specific analytics retention period or guarantee that third-party services collect no technical metadata.

## Custom analytics exclusions

Custom application analytics events are designed not to include client names, invoice references, free-text descriptions, invoice amounts, saved calculation records, payout CSV rows or uploaded file contents. Currency codes and selected feature metadata may be sent as described above. This describes custom event parameters in the application code; it is not a guarantee about all data Google may collect automatically through its services or browser integrations.

## CSV imports, previews and exports

- Payout reconciliation CSV files are read and processed in the browser; the reconciliation tool does not upload the file to a REALINR application server.
- FX history CSV files are read in the browser for local calibration and diagnostics; the calibration tool does not upload the file.
- Invoice drafts are assembled in the browser and opened in a print preview.
- CSV and spreadsheet exports are generated in the browser when the user chooses an export action.

Do not select statements or files containing bank account numbers, payment credentials, identity documents or unnecessary personal information. Use redacted data. Browser memory, download folders and other device-level locations are outside REALINR's control.

## Shareable scenario links

The monthly scenario-sharing feature places invoice-list text and selected scenario inputs in the URL. The payout snapshot link can include the invoice amount and currency. Anyone with the complete link may be able to read those values. URLs may be retained in browser history, copied into messages or logged by services handling the request. Do not include client names, invoice references, confidential commercial terms or other sensitive information in a shareable link.

## Clearing local data

Use browser site-data or privacy settings to clear stored data for the REALINR website. This removes local workspace records and preferences for that browser profile. It does not delete downloaded exports, copied links, browser history entries, analytics records already received by Google or logs held by hosting and rate-provider services. Individual tools may also provide clear/reset controls.

## Data minimisation

Do not enter passwords, API keys, one-time codes, card credentials, payment authentication details, full bank/payment account numbers or unredacted bank statements. Use the minimum information needed for an estimate or invoice draft. Review exports and share links before sending them. Avoid using the workspace on shared or public devices.

## Retention and limitations

REALINR does not operate a user account system or first-party server-side database for the workspace records described above. Local records remain until cleared or removed by browser/device actions. Third-party services and the hosting provider operate under their own terms, settings and retention practices. REALINR cannot delete information already received by those services from this page.

For security reporting, see [SECURITY.md](../SECURITY.md). Do not post private financial documents or personal data in public issues.


## Data lifecycle and user controls

Information is entered when a user types into a tool or selects a local file. REALINR does not require registration. Browser-stored records support local features such as invoice tracking, saved calculations and editable assumptions. Exchange-rate requests retrieve reference data; analytics events describe broad feature usage and selected interface interactions.

Workspace records remain in the current browser profile until removed by a tool control or browser/device action. A deletion in the interface or browser does not recall information already received by an external service. REALINR has no account portal for downloading, correcting or deleting a server-side workspace profile because it does not maintain such a profile.

## Cookies and similar technologies

The application's own workspace persistence described in this document uses browser `localStorage`. Google Analytics may use cookies or similar identifiers depending on Google's implementation, browser settings and the active configuration. Browser privacy controls, extensions and network settings may block or alter these technologies. The project does not claim that the website is entirely cookie-free.

## Security boundaries

- Browser localStorage is not a password-protected vault and the project does not promise encryption at rest for these records.
- Anyone with access to an unlocked browser profile or the ability to inspect its site data may be able to view saved workspace information.
- Browser extensions, malware, device backups, operating-system accounts and people with administrative access may fall outside the site's security boundary.
- Use an updated, trusted device; lock it when unattended; and avoid saving client information on shared or public computers.
- Print previews, downloaded exports and copied share links are separate copies. Clearing local site data does not remove them.
- Shareable links are not end-to-end encrypted private storage. Treat any values encoded in a link as information that its recipients and services handling the URL may see.

## Third-party policies and control

External services process requests under their own terms and privacy practices. REALINR does not control their infrastructure, security measures, retention periods or responses to legal requests. Relevant information:

- [Google Privacy Policy](https://www.google.com/policies/privacy/) and [Google Analytics information](https://support.google.com/analytics/answer/6004245).
- [Frankfurter API project](https://www.frankfurter.app/) for exchange-rate requests.
- [GitHub Pages documentation](https://docs.github.com/en/pages) for hosting.
- [Google Fonts privacy FAQ](https://developers.google.com/fonts/faq/privacy) for externally loaded fonts.

You can choose not to enter personal or commercial information, avoid optional tools, block analytics through browser controls or extensions, and clear local site data. Blocking an external service may affect features that depend on it.

## Changes to this notice

This notice should be reviewed when the application adds a new data collection purpose, storage location, analytics event category, third-party integration or sharing mechanism. The review date is the last documented review, not a guarantee that external providers' practices have remained unchanged.
