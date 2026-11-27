# Security policy

- Report vulnerabilities privately to the project owner; do not publish exploit details.
- Never commit credentials, Firebase service-account files, signing keys, or user data.
- Public API endpoints require verified Firebase ID tokens except `/health`.
- Admin access requires the Firebase custom claim `aether_admin`.
- Public chat has no MCP tools in this starter.
- Do not enable file processing or external write actions before security review.
- Rotate any credential that may have been exposed.
