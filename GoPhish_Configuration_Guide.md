# GoPhish Local Configuration and Validation Guide

1. Obtain GoPhish only from the official release page: https://github.com/gophish/gophish/releases
2. Run GoPhish in an isolated local environment. Keep the admin interface bound to localhost; do not expose it publicly.
3. Sign in and use a strong, unique administrator password. Do not include credentials in project evidence.
4. Import the supplied awareness email HTML/text asset and review its wording.
5. Import `Landing_Pages/Awareness_Landing_Page.html` as the educational landing page.
6. Keep **Capture Submitted Data OFF** and **Capture Passwords OFF**. Do not add credential fields.
7. For a local SMTP demonstration, start Mailpit with its SMTP listener bound to `127.0.0.1:1025` and its UI bound to `127.0.0.1:8025`.
8. Create a GoPhish SMTP sending profile pointing only to `127.0.0.1:1025`; use a synthetic `.invalid` recipient for local sink testing.
9. Use GoPhish's test-email action and verify the received message in the Mailpit UI.
10. Record precisely what the test proves: local SMTP acceptance only. A default GoPhish test message does not prove that the custom awareness template rendered or that an external mailbox received anything.
11. Keep screenshots and report claims aligned. Do not fabricate campaign metrics or treat synthetic sample data as real results.

## Actual local test record — 19 December 2026
The GoPhish test-email action succeeded and Mailpit displayed a message from `awareness@localhost` to `training-user@example.invalid`. The subject shown was `Default Email from GoPhish`. See `../04_Evidence/Mailpit_Test_Email_Received.png` and `../04_Evidence/Mailpit_Test_Email_Details.png`.

The GoPhish root listener response `404 page not found` is not a successful landing-page test. No external mail delivery or custom-template rendering is claimed.

Official project: https://github.com/gophish/gophish  
User guide: https://docs.getgophish.com/user-guide/
