# Architecture Decision Records

Short records of *why* things are built the way they are. One file per decision, numbered and never deleted. If a decision changes, write a new ADR that supersedes the old one.

| # | Decision | Status |
|---|----------|--------|
| [0001](0001-dnsmasq-over-kea.md) | Use dnsmasq for DHCP instead of Kea | Accepted |
| [0002](0002-defer-server-vlan.md) | Keep servers on VLAN 1 for now | Accepted |

## Template

```markdown
# NNNN — Title

**Date:** YYYY-MM-DD · **Status:** Proposed / Accepted / Superseded by NNNN

## Context
## Decision
## Consequences
```
