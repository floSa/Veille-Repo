---
schema: 1
depot: omlahore/RemoveMacAI
source_readme_sha: 6876ec6a3a24a1f7
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# omlahore/RemoveMacAI

> **Application et CLI macOS** qui désactivent Apple Intelligence et suppriment ses modèles.

## Le problème
Les réglages d'Apple Intelligence sont dispersés, et ses modèles occupent de la place sur le disque.

## Ce que ça fait vraiment
Coupe Siri, Writing Tools et autres fonctions, supprime les modèles et bloque leur retéléchargement.
Coupe aussi analytics, publicités et mises à jour en arrière-plan d'autres applications.
Montre chaque changement avant de l'appliquer et garde un journal pour annuler.
Exporte un profil de configuration pour un MDM.

## Comment c'est branché
```mermaid
flowchart TD
  APP["AppModel.swift"] --> ENG["Engine.swift"]
  CLI["main.swift"] --> ENG
  ENG --> CAT["Catalog.swift"]
  ENG --> TW["Tweaks.swift"]
  ENG --> ST["Storage.swift"]
  TW --> UAF["UAF.m"]
```

## Essayer
```bash
brew install omlahore/tap/removemacai
removemacai status
removemacai apply --preset recommended --dry-run
removemacai revert
```

## Coût et pièges
Gratuit (MIT) ; Pro à partir de 2,99 $ par mois pour le maintien automatique. Apple silicon requis. Application non notariée ; les simulateurs indisponibles et instantanés Time Machine sont supprimés sans passer par la corbeille.

## Ce que ce n'est pas
Ce n'est pas un désinstalleur des applications système d'Apple.
Dictée conservée, mais les applications utilisant les modèles embarqués d'Apple cessent de fonctionner.

## Alternatives
- pared (4evy) : le travail initial sur lequel l'outil s'appuie.

## Pour toi
Surveiller : utile si tu récupères du disque sur un Mac, à éviter si tu développes avec Foundation Models.

