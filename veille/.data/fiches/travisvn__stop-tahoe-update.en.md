# travisvn/stop-tahoe-update

> Profile and scripts that defer the major macOS upgrade, for cautious users.

## The problem
macOS keeps offering the next major version. An unwanted upgrade can break a work environment.

## What it actually does
Installs a configuration profile using Apple's official keys to defer major upgrades by 90 days.
Provides installation, verification and removal scripts.
A guide removes the red badge from System Settings.

## How it is wired
```mermaid
flowchart TD
  MC["profiles/deferral-90days.mobileconfig"] --> IN["scripts/install-profile.sh"]
  IN --> MAC["Profil installé"]
  MAC --> ST["scripts/status.sh"]
  UN["scripts/uninstall-profile.sh"] --> MAC
  RM["README.md"] --> IN
```

## Trying it
```bash
git clone https://github.com/travisvn/stop-tahoe-update.git
cd stop-tahoe-update
chmod +x ./scripts/*.sh
./scripts/install-profile.sh profiles/deferral-90days.mobileconfig
./scripts/status.sh
```

## Cost and gotchas
On recent macOS versions, you must approve the profile by hand in System Settings. The actual duration beyond 90 days is not guaranteed.

## What it is not
It is not a permanent block: Apple documents 90 days at most. The behavior may change from one version to another.

## Alternatives
No alternative named in the README.

## For you
Worth watching if your development machine is a Mac: a reversible deferral protects your environment, but does not replace a fleet policy.
