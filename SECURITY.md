# Security policy

- Never commit broker passwords, API keys, access tokens, or personal account identifiers.
- Keep secrets in environment variables or a local secrets manager, never in source files or committed JSON.
- The Codex `broker` skill is restricted to local ticket display and logging and does not submit orders.
- Do not enable unattended or automated live execution.
- If a secret is committed, revoke or rotate it immediately; deleting the file in a later commit does not remove it from Git history.
- Report security issues privately to the repository maintainer rather than posting credentials or exploit details publicly.
