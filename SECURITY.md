# Security policy

RenderDelta is in early development and does not have a stable release yet.

## Report privately

For a vulnerability that can expose private files, execute unintended commands, produce unverified cached video as if valid, or delete data, do not include exploit details or private information in a public issue. Use [GitHub private vulnerability reporting](https://github.com/theamodhshetty/RenderDelta/security/advisories/new) if available. If unavailable, open a minimal issue asking the maintainer for a private route without describing the vulnerability publicly.

Provide a sanitized reproduction, affected commit and versions, expected/actual behavior, and impact. Do not share real client media, credentials, personal paths, or access tokens.

## Trust boundary

The experimental external-renderer path executes user-approved local source code. It is not a sandbox. Do not run arbitrary third-party manifests or opt into external commands without inspection. RenderDelta has no mandatory hosted service or AI dependency. Unknown dependencies must default to safe rebuilding or refusal.

Avoid disclosure until the maintainer can investigate. No guaranteed response or fix timeline is promised for this early project.
