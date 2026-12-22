---
schema: 1
depot: ProjectClash/Clash-Client
source_readme_sha: 7107754e43773865
ecrite_le: 2026-12-22
nature: app
deploiement: SaaS
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ProjectClash/Clash-Client

> **Client proxy natif** à règles pour iPhone, iPad, Mac et Apple TV.

## Le problème
Utiliser des profils Clash ou mihomo sur les appareils Apple demande un client dédié.
Les dépôts d'origine de Clash ont été retirés.

## Ce que ça fait vraiment
Applications et extensions Apple lisant des profils YAML Clash/mihomo et des fournisseurs de règles.
Le noyau et l'adaptateur sont dans des dépôts séparés, à des révisions figées.
La version officielle est distribuée sur l'App Store.

## Comment c'est branché
```mermaid
flowchart TD
  L["Dependencies.lock.json"] --> B["scripts/bootstrap.py"]
  B --> C["scripts/configure.py"]
  C --> APP["apple/ClashClient"]
  APP --> UI["ClashClientUI"]
  UI --> KIT["ClashClientKit"]
  C --> CLI["cli"]
```

## Essayer
```sh
git clone https://github.com/ProjectClash/Clash-Client.git
cd Clash-Client
python3 scripts/bootstrap.py
python3 scripts/configure.py
```

## Coût et pièges
Compiler exige macOS, Xcode 27, XcodeGen, Go et un compte développeur pour signer sur appareil.
Projet récent ; il n'y a pas de tag de version des sources.

## Ce que ce n'est pas
Ce n'est pas un fournisseur de serveurs proxy.
Ce n'est pas affilié aux auteurs d'origine de Clash.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : réseau personnel sur appareils Apple, sans usage data.

