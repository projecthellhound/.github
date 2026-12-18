# Security Policy

This policy applies to all projects under the **Project-Hellhound** organization, including
Beast and our other tools, agents, and apps. Many of our tools run security tooling on their
operators' machines, so we take reports seriously and handle them privately.

## Reporting a vulnerability

**Please do not open a public issue or pull request for a security problem.**

Report it privately by email: **projectxhellhound@gmail.com**

Include as much of the following as you can:

- The project and the affected file(s) or component
- A short description, with steps to reproduce or a proof of concept (please keep it harmless)
- The impact you expect and the version or commit you tested
- How you would like to be credited, or whether you prefer to stay anonymous

## What to expect

- We acknowledge your report within **7 days**.
- We confirm whether we can reproduce it and keep you updated while we work on a fix.
- We follow a **90-day coordinated disclosure** timeline by default. We will ask you to keep
  the details private until a fix is released, and we are happy to agree on a different
  timeline if a fix needs more (or less) time.
- Once fixed, we credit you in the release notes or docs, unless you prefer not to be named.

Project-Hellhound is a community-driven lab and there is **no monetary bug bounty**. We are
genuinely grateful for good reports.

## What counts as a security issue

Examples of things we want to hear about:

- Anything that lets a website, another local user, or a network peer read secrets (API keys,
  config, findings) or control one of our tools without the operator's consent
- Command or argument injection in tool wrappers, or unsafe handling of target-supplied
  content that leads to unintended command execution
- **Bypasses of the scope and authorization gate** in our security tools, which is a core
  safety guarantee of those projects
- Leaking credentials, tokens, or session data in logs, reports, or exports
- Path traversal or unsafe file handling in imports, exports, or reports

Not security issues (please use a normal issue instead): missing hardening headers on a
site you control, bugs that need an already-compromised machine, and theoretical findings
with no realistic impact.

## Supported versions

Security fixes are made on the latest `main` branch and the latest release of each actively
maintained project. Please test against `main` before reporting.

Some editions of our tools are private and not publicly available. If you believe you have
found an issue in one of them, you can report it to the same address.

## Safe harbor

If you make a good-faith effort to follow this policy, test only against your own systems or
systems you are authorized to test, avoid accessing or modifying other people's data, and give
us reasonable time to fix the issue before disclosing it, we will not pursue action against
you for your research.

## Authorized use

Our security tools must only be used against systems you own or are explicitly authorized to
test. This policy covers vulnerabilities **in our projects themselves**; it is not permission
to test anyone else's systems.
