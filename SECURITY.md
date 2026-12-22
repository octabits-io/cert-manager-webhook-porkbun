# Security policy

## Supported versions

Fixes go into a new release of the latest version. Older versions are not
patched, so upgrading is how you get a fix.

## Reporting a vulnerability

Please report it privately, not in a public issue:
[report a vulnerability](https://github.com/octabits-io/cert-manager-webhook-porkbun/security/advisories/new).

Include the chart version, what an attacker needs, and what they gain. Leave
out real Porkbun API keys and check logs for them before pasting. If a key may
have been exposed, revoke it at Porkbun first.

This is a small project maintained on a best-effort basis, so there is no
guaranteed response time.

For a CVE in a dependency that is already public, a normal issue is fine. CI
scans the image and the dependencies weekly.

## Hearing about fixes

Security fixes are listed under "Security" in the
[changelog](CHANGELOG.md) and in the
[GitHub release](https://github.com/octabits-io/cert-manager-webhook-porkbun/releases)
notes, and the version is marked as a security update on Artifact Hub. To be
notified, watch this repository with **Custom → Releases** and
**Security alerts**.
