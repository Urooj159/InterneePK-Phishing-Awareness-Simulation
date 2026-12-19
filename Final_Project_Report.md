# Final Project Report — Phishing Awareness Simulation

**Organization context:** Internee.pk  
**Date:** 19 December 2026  
**Prepared by:** Student project submission  
**Version:** 3.0  
**Status:** Local GoPhish setup, synthetic-recipient campaign record, and Mailpit SMTP test documented

## 1. Executive summary
A local GoPhish environment was configured with an awareness email template, an educational landing page, a synthetic recipient group, and a localhost SMTP sending profile. The landing page does not request credentials, and the supplied settings screenshot shows `Capture Submitted Data` unchecked.

The newly supplied campaign evidence records one synthetic recipient with status `Email Sent`. GoPhish's results view shows one email sent and zero opens, clicks, submitted data, and reports. The campaign list screenshot shows the campaign as `In progress`. The recipient is `training-user@example.invalid`, a reserved synthetic address; therefore, this record is not evidence of delivery to an external mailbox or interaction by a real person.

A separate Mailpit test received GoPhish's default test email. That confirms the local SMTP test path, but it is not evidence that the custom awareness template or campaign message was received in Mailpit.

## 2. Objectives
- Prepare a phishing-awareness email and educational landing page.
- Configure GoPhish locally.
- Use a synthetic recipient for demonstration.
- Keep credential/data capture disabled.
- Record the campaign result export accurately.
- Verify local SMTP connectivity through Mailpit.
- Provide employee guidance on identifying and reporting phishing.

## 3. Environment and configuration
| Item | Configuration |
|---|---|
| GoPhish version | 0.12.1 |
| Admin interface | `https://127.0.0.1:3333` |
| Phishing listener | `http://127.0.0.1:8080` |
| Landing page | `InterneePK Phishing Awareness Landing Page` |
| Email template | `InterneePK Awareness Simulation` |
| Group | `Local_Awareness_Test_Group` |
| Recipient | `training-user@example.invalid` |
| Sending profile | `Local_Mailpit_Test` |
| SMTP host | `127.0.0.1:1025` |
| Sender | `awareness@localhost` |
| Mailpit UI | `http://127.0.0.1:8025` |

## 4. Campaign result snapshot
The supplied GoPhish campaign results screenshot and CSV export show the following:

| Metric | Recorded value |
|---|---:|
| Email sent | 1 |
| Email opened | 0 |
| Link clicked | 0 |
| Submitted data | 0 |
| Email reported | 0 |

The CSV contains one row for `training-user@example.invalid`, with status `Email Sent` and `reported=false`. The campaign list screenshot displays status `In progress`.

**Interpretation:** This is a single synthetic-recipient campaign record. The `.invalid` domain is reserved for non-deliverable examples, so the export does not establish delivery to an external mailbox or participation by a real employee. Zero opens/clicks/submissions/reports means no such events are recorded in this export. It does not demonstrate awareness effectiveness or a measured employee response.

## 5. Separate local SMTP verification
GoPhish's test-email action reported success, and Mailpit displayed a received message from `awareness@localhost` to `training-user@example.invalid`.

The received message subject was `Default Email from GoPhish`, and its body was the default GoPhish test message. This is a separate connectivity test. It does not verify custom-template rendering or receipt of the campaign email.

## 6. Privacy and safety controls
- The awareness landing page contains no password or MFA input fields.
- `Capture Submitted Data` is visibly unchecked in the supplied evidence.
- No credentials or sensitive personal information were collected.
- The campaign CSV shows zero submitted-data events.
- The only recipient shown is a synthetic `.invalid` address.
- The SMTP test endpoint is localhost-bound.

## 7. Training materials
The package includes an employee quick guide and a post-simulation learning message. These cover sender verification, suspicious links and attachments, urgency cues, independent verification, and reporting. The package does not include evidence that the materials were distributed to staff.

## 8. Limitations and evidence gaps
1. The campaign list is shown as `In progress`; the screenshot is a result snapshot.
2. The single CSV record uses a synthetic `.invalid` recipient and does not establish external delivery.
3. No open, click, submitted-data, or report events are recorded.
4. Mailpit received the default GoPhish test email, not the custom awareness template.
5. A dedicated custom-template preview screenshot is absent.
6. The root listener URL returned 404; a generated landing-page tracking URL was not independently validated.
7. No real employee participation, training distribution, or awareness-effectiveness metrics are evidenced.

## 9. Recommendations
- Keep credential capture disabled.
- Retain synthetic-only recipients for local demonstrations.
- If further validation is needed, capture a custom-template preview and test the generated landing-page route only within a controlled local environment.
- Keep future reporting tied to exported system events and clearly distinguish synthetic records from real-world delivery.
- Distribute the included learning materials through an appropriate channel if that is part of the project requirements.

## 10. Conclusion
The project package now includes GoPhish 0.12.1 evidence, local configuration, awareness assets, privacy settings, a one-recipient synthetic campaign result export, a separate Mailpit SMTP test, and training materials. The campaign export records one email-sent event and zero other interactions, while the campaign remains marked `In progress`. The evidence does not establish external delivery, real-user engagement, or measured awareness effectiveness.

## 11. Evidence appendix
See `../04_Evidence/Evidence_Register.md` for the evidence inventory and its interpretation.
