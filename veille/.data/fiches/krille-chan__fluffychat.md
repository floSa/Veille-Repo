---
schema: 1
depot: krille-chan/fluffychat
source_readme_sha: 1dea64d921b2083f
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: surveiller
---

# krille-chan/fluffychat

> **Messagerie Matrix open source en Flutter, simple, pour mobile, bureau et web.**

## Le problème
Les messageries propriétaires enferment les échanges et les clients Matrix paraissent souvent austères.

## Ce que ça fait vraiment
Messages, fichiers, vocaux, appels vidéo via Matrix RTC et partage de position.
Chiffrement de bout en bout avec sauvegarde et vérification par emojis.
Espaces, salons publics, modération, configuration MDM.

## Comment c'est branché
```mermaid
flowchart TD
  P["lib/pages"] --> C["lib/config"]
  W["lib/widgets"] --> U["lib/utils"]
  C --> U
  U --> M["matrix_sdk_extensions"]
  M --> S["Serveur Matrix"]
  W --> L["assets/l10n"]
```

## Essayer
```bash
git clone https://github.com/krille-chan/fluffychat.git
cd fluffychat
flutter run
```

## Coût et pièges
Compiler demande Flutter et Rust ; il faut un compte sur un serveur Matrix.
Les tests d'intégration nécessitent Docker.

## Ce que ce n'est pas
Pas un serveur Matrix. La licence AGPL impose de publier les modifications d'une version proposée en service.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller si ton équipe cherche une messagerie auto-hébergée, sans apport direct à la data.

