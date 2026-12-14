# Security policy

This policy applies to every repository in the [lychee-tools](https://github.com/lychee-tools) organization and to the packages published under the `@lychee-tools` npm scope.

## Reporting a vulnerability

Report a vulnerability privately through [GitHub private vulnerability reporting](https://docs.github.com/en/code-security/security-advisories/guidance-on-reporting-and-writing-information-about-vulnerabilities/privately-reporting-a-security-vulnerability): open the **Security** tab of the affected repository and choose **Report a vulnerability**. If the affected repository does not show that button, report it on [lychee-tools/lychee](https://github.com/lychee-tools/lychee/security/advisories/new) and name the repository.

Do not open a public issue, discussion, or pull request for a vulnerability, and do not disclose it elsewhere before a fix is available.

Include what the maintainers need to reproduce and assess the problem:

- The affected package or repository and its version or commit.
- A description of the vulnerability and its impact.
- Steps to reproduce it, ideally with a minimal proof of concept.
- The environment: Node.js and npm versions and the operating system.
- A suggested fix or mitigation, if you have one.
- Whether you want to be credited, and under what name.

## What to expect

Lychee is maintained by volunteers, so the following are targets, not guarantees:

- We aim to acknowledge a report within 7 days.
- We aim to share our assessment, including whether we accept the report as a vulnerability, within 30 days.
- We keep the reporter informed as we work on a fix; its timeline depends on severity and complexity.

We coordinate disclosure with the reporter. Once a fix is released, we publish a GitHub security advisory that credits the reporter unless they ask us not to.

## Supported versions

Each published package receives security fixes only on its latest minor release line. The packages are 0.x, where a minor release can be a breaking change, so older lines receive no fixes; upgrade to the latest release to get a fix.

## Scope

This policy covers vulnerabilities in the code and published packages of this organization. Report a vulnerability in a third-party dependency to that project; we pick up its fixed releases through our dependency updates.
