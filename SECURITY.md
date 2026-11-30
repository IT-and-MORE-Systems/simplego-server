# Security Policy

## Supported Versions

| Version | Supported          |
| ------- | ------------------ |
| latest  | :white_check_mark: |

SimpleGo Server is in active pre-release development (alpha). Security updates are applied
to the latest version on the main branch only.

## Reporting a Vulnerability

If you discover a security vulnerability in SimpleGo Server, please report it
privately using GitHub's **Private Vulnerability Reporting** feature on
this repository: https://github.com/IT-and-MORE-Systems/simplego-server/security

Do NOT open a public issue for security vulnerabilities.

**What to expect:**
- Acknowledgment within 72 hours
- Status update within 7 days
- Coordinated disclosure after a fix is available

**What to include:**
- Description of the vulnerability
- Steps to reproduce (if applicable)
- Affected component (SMP relay, XFTP relay, default configuration, packaging)
- The version or commit you tested
- Impact assessment

## Scope

The scope of this policy is the SimpleGo Server code and its defaults. Security-relevant areas include:
- The SMP relay for messages and the XFTP relay for files as built from this repository
- Our changes to the upstream code
- The hardened default configuration
- The onion-only network setup of the relays
- The Debian package and its signature, once published

## Vulnerabilities in Upstream Code

SimpleGo Server is a fork of [SimpleXMQ](https://github.com/simplex-chat/simplexmq) by SimpleX Chat Ltd.
If a vulnerability is in code that we have not changed, please also report it to SimpleX Chat
as described in their security policy:
https://github.com/simplex-chat/simplex-chat/blob/master/docs/SECURITY.md

We take over security fixes from upstream at once.

## Contact

For non-vulnerability security questions, open a regular GitHub issue.
