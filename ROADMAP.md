# Platform roadmap

[Back to overview](README.md) · [Official feature availability](https://docs.genzcloud.site/reference/roadmap/)

This page separates capabilities available to approved Developer Beta users from limited previews and ideas for later consideration. It is a directional snapshot, not a schedule or commitment.

## 01 · Available in Developer Beta

| Capability | Current scope |
| --- | --- |
| Static deployment | Publish HTML, CSS, JavaScript and other eligible static assets. |
| React/Vite | Build eligible source projects with a matching lockfile. |
| ZIP uploads | Deploy a supported source archive, subject to current platform checks and limits. |
| GitHub deployments | Deploy authorized repositories through supported connection and project workflows. |
| Release management | View deployment history, logs, live previews, and roll back to retained releases where available. |
| Resource monitoring | View recorded traffic, project usage, and applicable account and plan limits. |
| Developer tooling | Use the official CLI and docs for supported project and deployment workflows. |

Developer Beta is currently approval-based. Use of one feature does not grant unrestricted access to other capabilities. Quotas, access and security checks remain enforced.

### Developer ecosystem

GENZCLOUD's public developer resources complement the hosted platform:

- **CLI:** command-line access to supported project and deployment operations.
- **Docs:** install, deploy, authenticate, troubleshoot and read the API reference.
- **Templates:** starter websites using supported project types.
- **JavaScript/TypeScript SDK:** supported API operations with scoped credentials.
- **Examples:** practical ZIP, GitHub and API walkthroughs that can be tested locally.

Visit the [GENZCLOUD GitHub profile](https://github.com/genzcloud-dev) to discover the public repositories. Individual repository notes describe available versions, test coverage and limitations. Their existence does not imply all backend APIs are publicly available.

## 02 · Limited preview

| Capability | What that means |
| --- | --- |
| PostgreSQL | Database features are limited to the developer settings and access currently enabled. |
| Private package registry | Registry functionality is subject to preview access and platform configuration. |

Limited preview is not general availability. Verify what your own workspace supports before planning production use.

## 03 · Planned or under future consideration

| Direction | Why it might matter |
| --- | --- |
| General backend runtimes | Support additional application types beyond the current static and eligible React/Vite workflow. |
| Docker application hosting | Consider containerized application deployment after isolation, resource controls and operating requirements are addressed. |
| Kubernetes infrastructure | Explore infrastructure and scaling options when appropriate; it is not a currently available product promise. |
| Payment activation | Evaluate the operational and product requirements for offering paid service. |

**General backend runtimes and payments are currently disabled.** Docker or Kubernetes capabilities should not be assumed available to ordinary Developer Beta users. These are areas of future consideration; there are no dates or guarantees.

## 04 · Feedback and iteration

Suggestions should explain the problem, who is affected, and a useful outcome rather than assuming a specific implementation. Public feature requests help illuminate developer needs, but votes, labels, issue numbers, or discussion do not guarantee acceptance or a release date.

- [Request a feature](https://github.com/genzcloud-dev/genzcloud-roadmap/issues/new?template=02-feature-request.yml)
- [Report a non-security bug](https://github.com/genzcloud-dev/genzcloud-roadmap/issues/new?template=01-bug-report.yml)
- [Read contribution guidelines](CONTRIBUTING.md)
- [Official system status](https://genzcloud.site/status)

Check the [Developer Beta documentation](https://docs.genzcloud.site/get-started/developer-beta/) and the current dashboard for authoritative feature availability and limits.
