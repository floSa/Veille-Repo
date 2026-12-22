---
schema: 1
depot: ZenPrivacy/zen-desktop
source_readme_sha: 22386d31e423d34f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ZenPrivacy/zen-desktop

> **Bloqueur de publicités et traqueurs à l'échelle du système**, pour Windows, macOS et Linux.

## Le problème
Les extensions de navigateur ne bloquent pas les traqueurs des applications et du système.

## Ce que ça fait vraiment
Place un proxy local qui intercepte HTTP et HTTPS de toutes les applications.
Applique des listes hosts et de type EasyList.
Injecte du CSS et des scriptlets.
Montre l'historique des requêtes bloquées et la règle responsable.

## Comment c'est branché
```mermaid
flowchart TD
  UI["frontend/src/App.tsx"] --> BRG["internal/app"]
  BRG --> PX["internal/proxy"]
  PX --> CERT["internal/certgen"]
  STORE["filterliststore"] --> NR["networkrules"]
  PX --> NR
  PX --> AS["internal/asset"]
```

## Essayer
```bash
winget install ZenPrivacy.ZenDesktop
brew install --cask zen-privacy
curl -fsSL https://raw.githubusercontent.com/irbis-sh/zen-desktop/master/install.sh | sh
```

## Coût et pièges
Installe un certificat racine local pour intercepter HTTPS : à peser avant tout.
Configuration automatique du proxy sous Linux limitée à GNOME et KDE.

## Ce que ce n'est pas
Pas un VPN ni un antivirus.
Lire le script avant de le passer à `sh`.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : intéressant pour ton poste, mais un proxy HTTPS peut perturber les appels d'API et demande de la confiance.

