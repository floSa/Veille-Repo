---
schema: 1
depot: Mininglamp-OSS/octo-android
source_readme_sha: 840195285dd40b15
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# Mininglamp-OSS/octo-android

> **Client Android natif** de la messagerie OCTO, où des équipes conversent avec des agents IA.

## Le problème
Utiliser des agents depuis un mobile passe souvent par une page web peu adaptée.

## Ce que ça fait vraiment
Application Kotlin et Java reliée à `octo-server` par REST et WebSocket. Elle affiche les réponses en flux et l'identité des agents. Les messages passent par le SDK WuKongIM, les notifications par Firebase ou les SDK des constructeurs.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/"] --> LOGIN["wklogin/"]
  APP --> UI["wkuikit/"]
  APP --> PUSH["wkpush/"]
  UI --> IM["wkim/"]
  IM --> BASE["wkbase/"]
  PUSH --> MY["MyLibs/"]
```

## Essayer
```bash
git clone https://github.com/Mininglamp-OSS/octo-android.git
cd octo-android
./gradlew :app:assembleDebug
./gradlew :app:installDebug
```

## Coût et pièges
Il faut votre propre serveur `octo-server`. Pour distribuer : identifiant d'application, projet Firebase et clé de signature à vous. Le README propose aussi un APK publié.

## Ce que ce n'est pas
Ni le serveur ni les agents. Les chemins de modules du README diffèrent des modules `wk*` vus dans le code.

## Alternatives
Aucune citée dans le README ; `TangSengDaoDaoAndroid` est le projet d'origine, sans la couche agents.

## Pour toi
À surveiller surtout pour l'écosystème OCTO : le client seul n'apporte rien sans le serveur.

