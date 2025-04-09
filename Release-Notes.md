# Release Notes

Track updates across fleXRPL's Datadog deployment tools and Python libraries.

## Table of Contents
- [Current Versions](#current-versions)
- [Datadog Deployment Tools](#datadog-deployment-tools)
- [Python Libraries](#python-libraries)
- [Versioning Policy](#versioning-policy)
- [Support Timeline](#support-timeline)

[![PyPI User](https://img.shields.io/pypi/v/githubauthlib)](https://pypi.org/user/garotm/)
[![GitHub Releases](https://img.shields.io/badge/Deployments-Active-success)](https://github.com/fleXRPL/githubauthlib/deployments)
[![Downloads](https://pepy.tech/badge/githubauthlib)](https://pepy.tech/project/githubauthlib)

## Current Versions
| Project | Version | Status | Release Date |
|---------|---------|--------|--------------|
| [Datadog Healthcheck Deployer](https://pypi.org/project/datadog-healthcheck-deployer/) | 0.1.0 | Pre-Release | 2024-03-11 |
| [Datadog Monitor Deployer](https://pypi.org/project/datadog-monitor-deployer/) | 0.1.0 | Pre-Release | 2024-02-16 |
| [Datadog Dashboard Deployer](https://pypi.org/project/datadog-dashboard-deployer/) | 0.1.0 | Pre-Release | 2024-02-10 |
| [GitHubAuthLib](https://pypi.org/project/githubauthlib/) | 1.0.1 | Stable | 2024-01-28 |

## Datadog Deployment Tools

### Healthcheck Deployer
[![PyPI Version](https://img.shields.io/pypi/v/datadog-healthcheck-deployer)](https://pypi.org/project/datadog-healthcheck-deployer/)
[![Deployments](https://img.shields.io/badge/Deployments-Experimental-orange)](https://github.com/fleXRPL/datadog-healthcheck-deployer/deployments)
[![Downloads](https://pepy.tech/badge/datadog-healthcheck-deployer)](https://pepy.tech/project/datadog-healthcheck-deployer)

**Beta Release (0.1.0):**
- Added multi-region deployment support
- Fixed template validation edge cases
- Improved error handling for DNS checks

---

### Monitor Deployer
[![PyPI Version](https://img.shields.io/pypi/v/datadog-monitor-deployer)](https://pypi.org/project/datadog-monitor-deployer/)
[![Deployments](https://img.shields.io/badge/Deployments-Experimental-orange)](https://github.com/fleXRPL/datadog-monitor-deployer/deployments)
[![Downloads](https://pepy.tech/badge/datadog-monitor-deployer)](https://pepy.tech/project/datadog-monitor-deployer)

**Beta Release (0.1.0):**
- Initial threshold-based monitor support
- Basic Slack/Teams alert integration
- Template version migration helper

---

### Dashboard Deployer
[![PyPI Version](https://img.shields.io/pypi/v/datadog-dashboard-deployer)](https://pypi.org/project/datadog-dashboard-deployer/)
[![Deployments](https://img.shields.io/badge/Deployments-Experimental-orange)](https://github.com/fleXRPL/datadog-dashboard-deployer/deployments)
[![Downloads](https://pepy.tech/badge/datadog-dashboard-deployer)](https://pepy.tech/project/datadog-dashboard-deployer)

**Beta Release (0.1.0):**
- Initial Dashboard creation and deployment
- Basic Slack/Teams alert integration
- Template version migration helper

## Python Libraries

### GitHubAuthLib
[![PyPI Version](https://img.shields.io/pypi/v/githubauthlib)](https://pypi.org/project/githubauthlib/)
[![Deployments](https://img.shields.io/badge/Deployments-Production-brightgreen)](https://github.com/fleXRPL/githubauthlib/deployments)
[![Downloads](https://pepy.tech/badge/githubauthlib)](https://pepy.tech/project/githubauthlib)

**Version 2.1.0 Highlights:**
```python
# New OAuth device flow support
from githubauthlib import DeviceFlow

flow = DeviceFlow(client_id="flexrpl_ci")
flow.initiate()
```

- Added MFA bypass for CI/CD systems
- Reduced JWT token overhead by 40%
- Security: Rotated signing keys (2024-03-15)

## Versioning Policy
We follow semantic versioning (SemVer 2.0):
- **Major (X.0.0):** Breaking changes
- **Minor (1.X.0):** Backwards-compatible features
- **Patch (1.0.X):** Bug/security fixes

```mermaid
graph LR
    A[New Release] --> B{Major Change?}
    B -->|Yes| C[Increment Major]
    B -->|No| D{New Features?}
    D -->|Yes| E[Increment Minor]
    D -->|No| F[Increment Patch]
```

## Support Timeline
| Version | Status | Support Ends |
|---------|--------|--------------|
| ≥2.0.0  | Active | 2028-03-31 |
| 1.x.x   | Security Only | 2025-12-31 |
| ≤0.9.x  | EOL | 2026-06-30 |

---

[← Back to Documentation](Technical-Documentation) |  
[View All PyPI Releases](https://pypi.org/user/garotm/#projects) |  
[Report Version Issue](https://github.com/fleXRPL/.github/issues)