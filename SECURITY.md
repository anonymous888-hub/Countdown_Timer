# Security Policy

## Supported Versions

Security updates are applied to the latest `main` branch of `Countdown_Timer` (and its companion remote controller `Timer_Control`).

| Branch / Version | Supported |
| --- | --- |
| `main` (latest) | Yes |
| Older commits / unmerged forks | No |

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities.
Report vulnerabilities privately through GitHub's **Report a vulnerability** (Private Vulnerability Reporting) feature on this repository, or contact the repository owner directly.

## Deployment Security Checklist (Firebase)

Because Firebase Web SDK configuration values are public client identifiers, security depends on Firebase Console configuration:

1. **Realtime Database Rules:** Restrict read/write access under `users/$uid` strictly to `auth != null && auth.uid === $uid`.
2. **Authentication:** Disable open public sign-up if only authorized stage operator accounts should exist.
3. **API Key Restrictions:** Restrict browser API keys in Google Cloud Console by HTTP referrer to your authorized hosting domains.
