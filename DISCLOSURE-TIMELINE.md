# Disclosure timeline

| Date | Event |
|---|---|
| 2026-12-08 | Finding identified during source review of Nextcloud Server 35.0.3 |
| 2026-12-08 | Reproduced on a fresh local instance (`nextcloud:apache`, sqlite), four accounts, clean container reset before each run |
| 2026-12-08 | Precondition and both negative controls verified: read-only recipient rejected, link share tokens returned null, delete/recreate rules out caching |
| 2026-12-08 | Package prepared for submission |

## Intent

This is a metadata disclosure on an access control boundary. It is submitted as a missing
authorization check, not as privilege escalation. No exploit beyond reading the endpoint is
included, and no attempt was made to widen the impact beyond what the runtime evidence
supports.

## Scope statement

All testing was performed against a container started locally from the public
`nextcloud:apache` image. No production instance, no third-party account and no hosted
Nextcloud service was accessed at any point.
