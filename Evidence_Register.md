# Evidence Register

**Evidence integrity:** All evidence images and the supplied CSV export are retained as provided. The register distinguishes campaign-result evidence from the separate Mailpit SMTP test.

| ID | Evidence item | Status | File | What it supports / limitation |
|---|---|---|---|---|
| E01 | GoPhish dashboard | Available | `Gophish_Dashboard.png` | Dashboard access; version not visible here. |
| E02 | GoPhish local server startup | Available | `GoPhish_Localhost_Configuration.png` | Startup log and local listener configuration. |
| E03 | Email template source | Available | `../02_GoPhish_Assets/Email_Templates/InterneePK_Awareness_Simulation.html` and `.txt` | Source assets; no preview screenshot. |
| E04 | Landing-page preview | Available | `Awareness_Landing_Page.png` | Visual preview of awareness page. |
| E05 | Landing page saved in GoPhish | Available | `Gophish_Landing_Page_Saved.png` | Saved landing-page entry. |
| E06 | Capture Submitted Data setting | Available | `Gophish_Capture_Setting.png` | Submitted-data capture visibly unchecked. |
| E07 | Synthetic test group | Available | `Gophish_Users&Groups.png` | One synthetic recipient. |
| E08 | SMTP sending profile | Available | `Gophish_Sending_Profiles.png` | Local Mailpit SMTP profile. |
| E09 | Mailpit inbox receipt | Available | `Mailpit_Test_Email_Received.png` | Separate GoPhish default test message visible in local Mailpit. |
| E10 | Mailpit message details | Available | `Mailpit_Test_Email_Details.png` | Default test email; not the campaign template. |
| E11 | Phishing-server root response | Available with limitation | `Local_Phishing_Server_Verification.png` | Root path returned 404; not a successful tracking URL test. |
| E12 | GoPhish version and account settings | Available | `Account_Setting_Updated.png` | Version 0.12.1 and settings-updated banner; sensitive values masked. |
| E13 | Campaign list | Available | `Campaigns.png` | Campaign `InterneePK_Local_Awareness_Test` shown as In progress. |
| E14 | Campaign result counters | Available | `Campaign Successful.png` | 1 sent, 0 opened, 0 clicked, 0 submitted, 0 reported. Filename retained as supplied; counters are a snapshot, not proof of external delivery. |
| E15 | Updated dashboard campaign overview | Available | `Updated_Dashboard.png` | Dashboard reflects the same one-sent, zero-interaction result snapshot. |
| E16 | Campaign CSV export | Available | `../03_Analysis_and_Reporting/InterneePK_Local_Awareness_Test - Results.csv` | One synthetic `.invalid` recipient row, status Email Sent; not external delivery. |

## Screenshot inventory
- `Gophish_Dashboard.png`
- `GoPhish_Localhost_Configuration.png`
- `Gophish_Landing_Page_Saved.png`
- `Gophish_Capture_Setting.png`
- `Awareness_Landing_Page.png`
- `Gophish_Users&Groups.png`
- `Gophish_Sending_Profiles.png`
- `Mailpit_Test_Email_Received.png`
- `Mailpit_Test_Email_Details.png`
- `Local_Phishing_Server_Verification.png`
- `Account_Setting_Updated.png`
- `Campaigns.png`
- `Campaign Successful.png`
- `Updated_Dashboard.png`

## Evidence gaps
- Custom GoPhish email-template preview screenshot is absent.
- Generated landing-page tracking URL is not independently validated.
- Mailpit receipt is the default test message, not proof of campaign-message receipt.
- No real-user interactions or training distribution are evidenced.
