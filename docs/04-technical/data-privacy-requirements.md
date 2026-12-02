# Technical Data Privacy Requirements

Yeh document legal privacy rules (`07-legal/`) ko concrete engineering aur database controls mein translate karta hai.

## Data Classification
- **PII / Account Data:** Phone number, email, date of birth/age flags, device identifiers, session tokens.
- **User Content & Telemetry:** Uploaded videos, captions, comments, watch history, search queries, IP/device metadata.
- **Safety & Moderation Records:** Content reports, block relationships, moderation audit trails.

## Engineering Controls
- **Data Minimization:** Logs aur analytics events mein sirf zaroori fields store hon; raw OTPs ya secrets kabhi plain text mein log na hon.
- **Consent & Preference Flags:** User-level toggles (analytics, personalization, marketing) database mein auditable timestamps ke saath store hon aur downstream consumers unhe respect karein.
- **Access Control:** Production DB credentials, PII tables, aur internal moderation tools par least-privilege role access aur MFA mandatory ho.
- **Deletion & Retention:** Account deletion workflow user profile unlink/anonymize kare, active sessions revoke kare, aur retention policy ke mutabik personal data/media purge jobs trigger kare.
