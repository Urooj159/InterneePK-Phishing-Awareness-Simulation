# Internee.pk — Phishing Awareness Simulation

**Prepared:** 19 December 2026  
**Platform:** GoPhish 0.12.1 and Mailpit, configured on localhost  
**Package status:** Local configuration, one synthetic-recipient campaign record, campaign result export, and SMTP test evidence documented.

## 1. Project purpose
This project demonstrates a controlled phishing-awareness exercise using GoPhish. It includes an awareness email template, an educational landing page, a synthetic recipient group, a localhost SMTP sending profile, and employee learning materials.

## 2. Work completed and evidence
| Component | Recorded outcome | Evidence |
|---|---|---|
| GoPhish version | 0.12.1 visible in Account Settings | `04_Evidence/Account_Setting_Updated.png` |
| GoPhish dashboard | Dashboard accessible locally | `04_Evidence/Gophish_Dashboard.png`, `Updated_Dashboard.png` |
| Local phishing listener | `http://127.0.0.1:8080` | `GoPhish_Localhost_Configuration.png` |
| Awareness landing page | Saved in GoPhish and previewed | `Gophish_Landing_Page_Saved.png`, `Awareness_Landing_Page.png` |
| Credential/data capture | `Capture Submitted Data` visibly OFF | `Gophish_Capture_Setting.png` |
| Email template | HTML/text assets included; user confirmed saved in GoPhish | `02_GoPhish_Assets/Email_Templates/` |
| Synthetic recipient | `training-user@example.invalid` in `Local_Awareness_Test_Group` | `Gophish_Users&Groups.png` |
| SMTP profile | `Local_Mailpit_Test`, `awareness@localhost`, `127.0.0.1:1025` | `Gophish_Sending_Profiles.png` |
| Local SMTP connectivity test | Default GoPhish test email received by Mailpit | `Mailpit_Test_Email_Received.png`, `Mailpit_Test_Email_Details.png` |
| Campaign record | GoPhish results show 1 email sent, 0 opened, 0 clicked, 0 submitted, 0 reported | `Campaign Successful.png`, `Updated_Dashboard.png`, results CSV |

## 3. Campaign result — read carefully
The supplied GoPhish campaign results screenshot and CSV record one synthetic recipient, `training-user@example.invalid`, with status `Email Sent`. The result counters show:
- Email sent: **1**
- Email opened: **0**
- Link clicked: **0**
- Submitted data: **0**
- Email reported: **0**

The campaign list screenshot shows status **In progress**. The export is a single synthetic-recipient event record, not evidence of a real employee or public mailbox. The `.invalid` domain is reserved for non-deliverable examples. The campaign results therefore document the GoPhish local synthetic test record only; they do not establish external delivery, real-user interaction, or awareness effectiveness.

The Mailpit screenshots are a separate SMTP connectivity test. They show the GoPhish **default test email**, not the custom awareness template or necessarily the campaign message. Do not combine these two evidence streams into a claim that the campaign message was received in Mailpit.

## 4. Privacy and safety
- The only campaign recipient in the export is the synthetic `.invalid` address.
- The landing page contains no password or MFA collection form.
- `Capture Submitted Data` is visibly disabled in the supplied screenshot.
- No credentials or sensitive personal information were collected; campaign counter for submitted data is zero.
- The SMTP test profile is bound to localhost (`127.0.0.1`).

## 5. Limitations
- No real employees or external mailboxes are represented.
- The campaign status screenshot reads `In progress`; the result counters are a snapshot, not a completed effectiveness evaluation.
- The campaign CSV's `Email Sent` status records GoPhish's event status; it is not proof of delivery to an external inbox.
- Mailpit confirms receipt only of the separate default GoPhish test message.
- No opened/clicked/submitted/reported events are recorded.
- Training-material distribution is not evidenced.

## 6. Package map
- `01_Project_Documentation/` — scope, execution, and actual configuration.
- `02_GoPhish_Assets/` — email and landing-page assets.
- `03_Analysis_and_Reporting/` — final report, result export, and interpretation.
- `04_Evidence/` — original screenshots and evidence register.
- `05_Training_Materials/` — employee quick guide and learning message.

## 7. References
- GoPhish: https://github.com/gophish/gophish
- GoPhish user guide: https://docs.getgophish.com/user-guide/

## 8. Media deliverables
- `Project_Showcase_Video.mp4` — narrated 1080p project showcase.
- `Project_Voiceover_Audio.mp3` — matching English narration.
- `Project_Video_Voiceover.txt` — complete narration text.
