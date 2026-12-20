# Install the Wazuh Agent on OPNsense (FreeBSD ports)

**Last tested:** YYYY-MM-DD · **Risk:** Low

## Purpose

Enroll OPNsense in Wazuh using the maintained FreeBSD package instead of the stagnant `os-wazuh-agent` plugin.

## Prerequisites

- SSH admin user with the **Login shell** set (e.g. `/bin/csh`) **and** the "Shell account access" privilege. Missing either one makes login fail with no clear error.
- Wazuh manager reachable at 10.0.0.230

## Steps

1. _Paste in your existing `opnsense-wazuh-agent-setup.md` procedure here._

## Gotchas

- OPNsense's default shell is csh/tcsh, where quoted heredocs (`<<'EOF'`) hang at a `?` prompt. Run `sh` first or edit with `vi`.
- Ports-installed packages are **not** in `config.xml`. After restoring config to new hardware, reinstall the agent by hand.

## Validation

- [ ] Agent shows **Active** in the Wazuh dashboard
