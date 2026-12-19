# Scope and Rules of Engagement

## Project scope
This package covers preparation of a local phishing-awareness demonstration using GoPhish, a non-credential-collecting awareness landing page, synthetic recipient data, a localhost SMTP sink, and employee education materials.

## Included
- One awareness email template (HTML and text assets).
- One educational landing page.
- GoPhish local configuration evidence.
- One synthetic test recipient using the reserved `.invalid` domain.
- Local SMTP test using Mailpit bound to loopback.
- Awareness quick guide and learning message.

## Excluded
- External email delivery or use of real employee addresses.
- Credential harvesting, password/MFA testing, or collection of sensitive information.
- Malware, payloads, executable attachments, persistence, exploitation, or account access.
- Claims about employee susceptibility, click rates, delivery rates, or reporting rates.
- Any inference that a local SMTP sink represents an external mail system.

## Data minimization
Use synthetic test data only. Do not collect passwords, MFA codes, tokens, payment information, personal documents, or unnecessary personal identifiers. Keep raw test data local and remove it when no longer needed.

## Stop conditions
Stop the local test if it unexpectedly reaches an external service, uses a real recipient, exposes the admin interface beyond the intended local environment, or collects sensitive information.
