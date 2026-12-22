# celzero/rethink-app

> **Firewall, encrypted DNS and multi-tunnel VPN** for Android, without root access.

## The problem
Android applications communicate without the user seeing with whom.
Blocking per application or encrypting DNS requires several tools.

## What it actually does
Captures traffic through a local VPN, cuts network access by application, domain or IP, depending on screen or network state.
Resolves over DoH, DoT, ODoH or DNSCrypt with blocklists.
Routes applications to WireGuard, SOCKS5 or HTTP CONNECT.
Logs connections.

## How it is wired
```mermaid
flowchart TD
  V["BraveVPNService.kt"] --> T["TunFlowManager.kt"]
  T --> F["FirewallManager.kt"]
  T --> D["TunDnsManager.kt"]
  T --> P["ProxyManager.kt"]
  D --> L["DnsLogTracker.kt"]
  L --> DB["LogDatabase.kt"]
```

## Trying it
No command: install from F-Droid, Google Play or Obtainium.

## Cost and gotchas
Free, Apache-2.0; the RPN relay network is paid from $1.75/month.
The default resolver is Rethink's, change it as needed.

## What it is not
Neither an anonymity tool, nor an antivirus, nor a classic firewall.
Per-application and DNS request tracking is approximate on old Android versions.

## Alternatives
Not documented in the README.

## For you
Worth watching personally to control what your phone sends; no direct link with data.
