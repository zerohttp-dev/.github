# Security Policy

## Supported Versions

Security fixes are provided for the latest tagged release of each module and
for the current pre-release line. Older major versions are not supported unless
a security advisory says otherwise.

| Version | Supported |
| --- | --- |
| Latest release of each module | Yes |
| Current pre-release line | Yes, until superseded |
| Older major versions | No |

## Reporting a Vulnerability

Do not open a public issue, pull request, or discussion for a suspected
vulnerability.

Report it privately through GitHub:

1. Open the repository that contains the affected code, for example
   `zerohttp-dev/zerohttp`, `zerohttp-dev/config`, or `zerohttp-dev/contrib`.
2. Open the Security tab and select "Report a vulnerability".

GitHub private vulnerability reporting is enabled on every repository. If the
option is not available for the affected repository, report it on
`zerohttp-dev/zerohttp` and name the other repository in the report.

Please include:

- the affected module and version, including the import path;
- the Go version, operating system, and any relevant configuration;
- a minimal reproducer or proof of concept;
- the impact you believe the issue has;
- whether you plan to publish the finding, and any deadline you are working to.

We aim to acknowledge a report within 7 days, agree on a disclosure timeline
after triage, and publish a GitHub security advisory when a fix ships. We will
credit you in the advisory unless you ask us not to.

## Scope

This policy covers the modules published under `go.zerohttp.dev`. Example
applications and starters show how to use the framework and are fixed as
needed, but they are not supported products.

## Safe Harbor

We will not pursue legal action against researchers who act in good faith,
follow this policy, avoid privacy violations and service disruption, and give
us reasonable time to fix an issue before public disclosure. If in doubt, ask
us privately first.
