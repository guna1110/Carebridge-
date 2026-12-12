# Security and responsible-use notes

This project is a local demonstration only. Do not enter real patient health
information, personal identifiers, or upload real medical records.

Before any real-world pilot, commission independent security and privacy
reviews. Implement strong authentication, least-privilege case-specific access,
CSRF protection, MFA, rate limiting, encrypted private object storage, short-
lived signed URLs, malware scanning, audit logging, backups, deletion and
retention controls, incident response, and applicable legal/privacy reviews.
Never expose uploaded files through a public static folder.
