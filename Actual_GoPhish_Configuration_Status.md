# Actual GoPhish Configuration and Results

**Recorded:** 19 December 2026  
**Environment:** GoPhish and Mailpit on localhost

## Software and local services
- GoPhish version shown in Account Settings: **0.12.1**.
- Phishing-server listener: `http://127.0.0.1:8080`.
- Admin interface: `https://127.0.0.1:3333`.
- Evidence: `../04_Evidence/Account_Setting_Updated.png` and `../04_Evidence/GoPhish_Localhost_Configuration.png`.
- A request to the phishing-server root returned `404 page not found`; this is not proof of a valid generated landing-page route.

## Awareness assets
- Landing page name: `InterneePK Phishing Awareness Landing Page`.
- Source: `../02_GoPhish_Assets/Landing_Pages/Awareness_Landing_Page.html`.
- Saved in GoPhish and previewed, according to the supplied screenshots.
- `Capture Submitted Data`: OFF in `../04_Evidence/Gophish_Capture_Setting.png`.
- Email template: `InterneePK Awareness Simulation`; subject `A quick account-safety check`.
- HTML and text source files are included. A dedicated template-preview screenshot is not present.

## Synthetic recipient and SMTP profile
- Group: `Local_Awareness_Test_Group`.
- Recipient: `Test User <training-user@example.invalid>`.
- Sending profile: `Local_Mailpit_Test`.
- Sender: `awareness@localhost`.
- SMTP: `127.0.0.1:1025`; credentials blank.
- Mailpit UI: `http://127.0.0.1:8025`.
- Evidence: `Gophish_Users&Groups.png`, `Gophish_Sending_Profiles.png`.

## Campaign result evidence
- Campaign name: `InterneePK_Local_Awareness_Test`.
- Campaign list screenshot shows status `In progress`.
- Results screenshot counters: 1 Email Sent, 0 Email Opened, 0 Clicked Link, 0 Submitted Data, 0 Email Reported.
- CSV export contains one record for `training-user@example.invalid`, status `Email Sent`, `reported=false`.
- Evidence: `../04_Evidence/Campaigns.png`, `../04_Evidence/Campaign Successful.png`, `../04_Evidence/Updated_Dashboard.png`, and `../03_Analysis_and_Reporting/InterneePK_Local_Awareness_Test - Results.csv`.
- Interpret this as a single synthetic-recipient GoPhish campaign record. The `.invalid` address is reserved and does not represent an external mailbox or real participant. The campaign list is shown as `In progress`.
- Do not describe the record as confirmed external delivery or claim employee engagement.

## Separate Mailpit SMTP test
- Mailpit received a GoPhish test message from `awareness@localhost` to `training-user@example.invalid`.
- Its subject was `Default Email from GoPhish` and its body was the GoPhish default test message.
- This verifies the separate local SMTP test path only. It does not prove that the custom awareness template or campaign message was received in Mailpit.

## Settings and gaps
- Account Settings screenshot shows GoPhish version 0.12.1 and a successful settings update banner. Sensitive fields are masked in the screenshot; do not publish secrets.
- Webhooks were not configured.
- No opened, clicked, submitted, or reported campaign events are recorded.
- No real mailbox delivery or employee participation is evidenced.
- No template-preview screenshot or generated tracking URL validation screenshot is present.
