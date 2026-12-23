# Security Policy

## Current state

AgentForge is in **product discovery**. The repository contains documentation only. There is no executable software, release, or package, so there is no supported version yet.

Security issues can still affect this repository, for example committed secrets, or documentation that recommends an unsafe practice. Please report them.

## How to report

**Do not open a public issue containing vulnerability details.**

1. **Preferred:** Use GitHub's private vulnerability reporting. Open the repository's **Security** tab and select **Report a vulnerability**, or go straight to the [private report form](https://github.com/Limhai12-OB/AgentForge/security/advisories/new). You need a GitHub account. The report is visible only to you and the maintainer until an advisory is published.
2. **Only if that option isn't available:** Open a public issue titled "Request for private security contact" with **no details**, and the maintainer will arrange a private channel.

Please include what you found, where it is, its potential impact, and how to reproduce it. The maintainer will acknowledge reports as soon as practicable. This is an early-stage, single-maintainer project, so no response-time commitment is made yet.

> Private vulnerability reporting is enabled for this repository. This was verified through GitHub's API on 2026-12-23 (decision PD-022).

## Planned security functionality (not implemented)

AgentForge's future design treats security as a core principle. See [Engineering philosophy](docs/discovery/ENGINEERING_PHILOSOPHY.md) (EP-07) and the [Risk register](docs/discovery/RISK_REGISTER.md). Planned measures include read-only scope verification, no telemetry, and treating repository content as untrusted. **None of these exist yet.**

Note that AgentForge's agent **instructions are advisory**. They guide AI agents but are not security controls, and they can't prevent an agent from taking an unsafe action. The planned scope check is also not a preventive control: it reports out-of-scope changes after they happen, and a pass is not a security assessment. Use your agent's own permission and sandbox features for enforcement.
