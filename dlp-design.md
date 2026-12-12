# DLP Rule Design (Nimbus SaaS Co., fictional)

> **DESIGN ONLY. Nothing here has been built or tested yet.** Menu names and options in Microsoft Purview change often, so follow the current Microsoft Learn pages when building.

## Scope

Email and file sharing in a lab Microsoft 365 test tenant, with test users and synthetic data only. One extra rule (DLP-06) covers pasting or uploading to AI tools. It needs extra licences, so it may stay on paper.

## Data types

| Data type | Level | How it is detected |
|---|---|---|
| Payment card number | Restricted | Built-in sensitive information type for credit card numbers |
| National ID number (US SSN pattern, for the lab) | Restricted | Built-in sensitive information type |
| Files labelled Restricted | Restricted | Sensitivity label |
| Files labelled Confidential | Confidential | Sensitivity label |
| Lists of customer email addresses | Confidential | Count of email addresses in one message (custom rule, stretch goal) |

## Rules

| ID | What it detects | Where | Action | Why |
|---|---|---|---|---|
| DLP-01 | One or more payment card numbers | Email to outside recipients | Block, show a policy tip, notify the Security lead | Card numbers are Restricted and should never leave by email |
| DLP-02 | One or more national ID numbers | Email to outside recipients | Block, show a policy tip, notify the Security lead | Same reason. High harm if leaked |
| DLP-03 | Files labelled Restricted | Sharing from SharePoint or OneDrive with outside people | Block external sharing | The label already says the file must not leave |
| DLP-04 | Files labelled Confidential | Sharing with outside people | Warn and ask for a business reason, record it | Sharing may be valid, so allow it with a record |
| DLP-05 | Ten or more customer email addresses in one message | Email to outside recipients | Audit only and notify | Likely a customer list, but the rule is new and may produce false alarms |
| DLP-06 | Payment card numbers, national ID numbers or code containing keys, pasted or uploaded to an unapproved AI site | Browser or endpoint DLP on a managed test device | Block, show a policy tip, create an alert for the [AI tool leak playbook](ai-tool-leak-playbook/playbook.md). The approved AI tool stays allowed | Staff use AI tools every day, and pasted data leaves by a path that email rules do not see. Needs browser or endpoint DLP licensing and an onboarded device. If I cannot run it, the design stays on paper |

## Design choices

- **Start in test or simulation mode** and scope to the test users. Turn enforcement on only after the tests look right.
- **Block, warn or audit by harm.** Restricted data is blocked. Confidential data is warned and recorded. A new, noisy rule starts as audit only.
- **Allow internal sends.** The rules only act on outside recipients.
- **No override for Restricted data.** For Confidential data, an override needs a written reason.

## Known gaps to check in the lab

- Other leak paths: chat, personal cloud storage and browser uploads. These need endpoint or browser DLP and are not covered here. AI tools are designed in DLP-06 but need the same extra licences.
- Encrypted attachments and password-protected files may not be scanned.
- Numbers that look like cards but are not (order numbers, phone numbers) may cause false positives.
