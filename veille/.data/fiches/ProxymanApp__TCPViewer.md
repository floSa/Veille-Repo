---
schema: 1
depot: ProxymanApp/TCPViewer
source_readme_sha: fa15d4bcdc62c6b3
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: surveiller
---

# ProxymanApp/TCPViewer

> Analyseur de paquets natif macOS, pour développeurs qui déboguent le réseau avec une interface claire.

## Le problème
Wireshark est riche mais peu natif sur Mac. Retrouver quelle application ou quel domaine émet un paquet demande du travail.

## Ce que ça fait vraiment
Capture via `libpcap` et dissèque avec les bibliothèques Wireshark ; ouvre et exporte des fichiers PCAP et PCAPNG.
Groupe par application, domaine ou IP, et suit les flux TCP et UDP.
Une CLI `tcpviewer-cli` et un serveur MCP automatisent l'application ; le MCP est réservé à la version PRO.

## Comment c'est branché
```mermaid
flowchart TD
  NI["Features/NetworkInspector"] --> LIVE["LiveCapture NativeLiveCaptureSession"]
  LIVE --> DIS["Dissection WiresharkEpanSession"]
  DIS --> MOD["Models PacketModels"]
  LIVE --> HELP["TCPViewerHelperTool"]
  CLI["tcpviewer-cli"] --> MCP["Features/MCP"]
  MCPB["tcpviewer-mcp"] --> MCP
  MCP --> NI
```

## Essayer
```bash
brew install cmake ninja meson pkg-config autoconf automake libtool
git submodule update --init --recursive
./scripts/bootstrap-wireshark.sh
xcodebuild -project TCPViewer.xcodeproj -scheme TCPViewer build
```

## Coût et pièges
Mac Apple Silicon sous macOS 15 ou plus ; compiler demande Xcode 16 et la construction de Wireshark depuis les sources. La fonction MCP est payante (PRO) ; le README annonce GPL-2.0-ou-ultérieure, à confirmer.

## Ce que ce n'est pas
Ce n'est pas un proxy HTTPS : rien n'indique un déchiffrement TLS. Il ne tourne ni sur Linux ni sur Windows.

## Alternatives
Aucun dépôt alternatif nommé dans le README (Wireshark est cité comme référence).

## Pour toi
À surveiller si tu débogues sur Mac des appels réseau d'agents ou de services, mais le MCP payant limite l'intérêt pour l'automatisation.

