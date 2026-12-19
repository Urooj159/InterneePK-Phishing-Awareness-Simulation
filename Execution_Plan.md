# Execution Plan and Completion Record

| Workstream | Activity | Status | Evidence / limitation |
|---|---|---|---|
| Preparation | Prepare a synthetic-only local demonstration | Complete | Scope and rules included |
| Design | Prepare awareness email, landing page, and learning materials | Prepared | HTML/text assets and training material included; dedicated template preview absent |
| GoPhish setup | Configure local services and assets | Complete for documented setup | Dashboard, startup, landing page, group, profile, and version screenshots |
| Privacy settings | Keep submitted-data capture disabled | Verified | `Gophish_Capture_Setting.png` |
| Campaign | Record one synthetic-recipient campaign result | Recorded | Results screenshot and CSV: 1 sent, 0 opened, 0 clicked, 0 submitted, 0 reported; status In progress |
| SMTP validation | Send GoPhish test message to local Mailpit | Complete | Mailpit received default GoPhish test email; not the custom template |
| Landing URL validation | Validate generated tracking URL | Not evidenced | Root URL returned 404; this is not a successful route test |
| Training | Prepare employee phishing guidance | Prepared | Guide and learning message included; distribution not evidenced |
| Reporting | Document observed results and limitations | Complete | Final report and results status file |

## Configuration checklist
- [x] GoPhish dashboard accessible on localhost.
- [x] GoPhish version 0.12.1 recorded in Account Settings screenshot.
- [x] Phishing listener configured on `127.0.0.1:8080`.
- [x] Awareness landing page saved.
- [x] `Capture Submitted Data` visibly OFF.
- [x] Email template HTML/text assets prepared and saved in GoPhish.
- [x] Synthetic group created with `training-user@example.invalid`.
- [x] Local SMTP profile saved for `127.0.0.1:1025`.
- [x] Campaign results export included: one synthetic email-sent record.
- [x] Mailpit received separate default GoPhish test email.
- [ ] Custom email-template preview screenshot.
- [ ] Generated landing-page tracking URL independently validated.
- [ ] Training-material distribution evidenced.

## Validation boundary
The campaign CSV documents a GoPhish event for a synthetic `.invalid` address. It is not external delivery or a real-user interaction. Mailpit screenshots document a separate default test message only.
