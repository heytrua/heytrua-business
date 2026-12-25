 # Security Policy

Do not disclose exploitable vulnerabilities in public issues. Contact maintainers privately through the organisation's security contact or GitHub private vulnerability reporting.

Secrets never enter Git; enforce tenant scoping on every data path; verify webhook signatures and prevent replay; authenticate and authorise API and realtime operations; validate untrusted input; treat model output and retrieved content as untrusted; redact credentials and unnecessary personal data from logs; use least-privilege provider credentials and rotate exposed secrets.
