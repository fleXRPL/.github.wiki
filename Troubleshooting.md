# fleXRPL Support Hub

Get assistance with fleXRPL tools and libraries. Our community-driven support ensures timely help for Python, Swift, and XRPL integration challenges.

## Table of Contents
- [Before Asking](#before-asking)
- [Support Channels](#support-channels)
- [Reporting Issues](#reporting-issues)
- [Troubleshooting](#troubleshooting)
- [Security Concerns](#security-concerns)
- [Community Help](#community-help)
- [Enterprise Support](#enterprise-support)

## Before Asking
1. ✅ Check [Troubleshooting Guide](Troubleshooting)
2. ✅ Verify environment requirements:
   ```bash
   # Python (3.10+)
   python --version
   
   # Swift (5.9+)
   swift --version
   ```
3. ✅ Check package versions:
   ```bash
   # PyPI packages
   pip show flexrpl

   # Swift Package Manager
   swift package show-dependencies
   ```

## Support Channels

### 🐞 GitHub Discussions
- [Q&A Forum](https://github.com/fleXRPL/.github/discussions/categories/q-a)
- Best for: Technical queries, bug reports, feature requests

### 💬 Community Chat
[![Join Discord](https://img.shields.io/badge/Discord-Community-5865F2?logo=discord&logoColor=white)](https://discord.gg/Z8SD3EP7)
- Real-time help from core maintainers
- Dedicated channels: `#python-support`, `#swift-dev`, `#xrpl-integration`
- Live office hours every Wednesday 15:00 UTC

### 📦 PyPI Resources
[![PyPI Profile](https://img.shields.io/badge/PyPI-garotm-%230175C2?logo=pypi&logoColor=white)](https://pypi.org/user/garotm/)
- Official Python package repository
- Installation guides and version history
- Verified maintainer profile

## Reporting Issues
**Bug Report Template:**
```markdown
## Environment
- OS: [e.g. macOS Ventura 13.4]
- Python: [e.g. 3.11.4]
- Swift: [e.g. 5.9.2]
- Package Version: [e.g. flexrpl==2.3.1]
- XRPL Network: [Testnet/Mainnet]

## Steps to Reproduce
1. 
2. 
3. 

## Expected vs Actual
✅ Expected: 
❌ Actual: 

## Additional Context
[Logs/screenshots/XRP Ledger transaction ID]

## Troubleshooting
### Python Package Management
```bash
# Clean installation
pip uninstall flexrpl -y
pip cache purge
pip install flexrpl --no-cache-dir

# Dependency conflicts
pip install flexrpl==2.3.1  # Specify exact version
```

### Swift Package Manager
```swift
// In Package.swift
dependencies: [
    .package(url: "https://github.com/fleXRPL/fleXRPL.git", .exact("2.3.1"))
]
```

## Security Concerns
**Responsible Disclosure:**
- Email: [security@flexrpl.org](mailto:security@flexrpl.org)
- PGP Key: [Public Key](Security-Practices#pgp-key)
- Include reproduction steps and impact analysis

## Community Help
### Become a Support Hero
1. Answer questions in [Discord #help-channel](https://discord.gg/Z8SD3EP7)
2. Validate reported issues
3. Improve [Documentation](Technical-Documentation)

Rewards:
- 🏅 Discord Role: `Community Champion`
- 📈 Leaderboard in #announcements
- � Priority package review status

## Enterprise Support
For commercial-grade support:  
[![Contact Sales](https://img.shields.io/badge/Contact_Sales-Enterprise_Support-blue?logo=microsoft-teams)](mailto:support@flexrpl.org)

Includes:
- 24/7 SLA guarantees
- Dedicated engineering support
- Private audit reports
- Custom XRPL integration consulting

---

[← Back to Documentation](Technical-Documentation) | [View Open Issues](https://github.com/fleXRPL/fleXRPL/issues)
```

**Key Changes:**
1. Replaced Stack Overflow with PyPI resources section
2. Added PyPI profile badge linking to your account
3. Included package version checks in "Before Asking" section
4. Added troubleshooting for Python/Swift package management
5. Updated community rewards with package-related benefits
6. Modified bug report template to include package versions

The PyPI section now serves as both a verification point for package authenticity and a troubleshooting reference. The badge uses PyPI's official blue color (#0175C2) and logo.