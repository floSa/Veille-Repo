---
schema: 1
depot: metasequoiaime/MetasequoiaImeTsf
source_readme_sha: a59204b4bc0be073
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# metasequoiaime/MetasequoiaImeTsf

> **Méthode de saisie chinoise libre pour Windows 10 et 11, bâtie sur TSF.**

## Le problème
Saisir le chinois sous Windows passe souvent par des logiciels fermés.

## Ce que ça fait vraiment
Une DLL TSF dialogue avec un processus serveur séparé.
Le moteur convertit les frappes en candidats avec un modèle n-gramme.
Le dossier ui dessine la fenêtre de candidats selon des skins.
Des scripts construisent le dictionnaire et le paquet d'installation.

## Comment c'est branché
```mermaid
flowchart TD
  WIN["windows/src"] --> SRV["server/src"]
  SRV --> ENG["engine/contracts"]
  SRV --> UI["ui/src"]
  UI --> SK["skins"]
  ENG --> NG["engine/ngram"]
  SCR["scripts/build-dictionary.py"] --> LM["language-model"]
  LM --> NG
```

## Essayer
Aucune commande dans le README. Installation via les Releases ou le site officiel.

## Coût et pièges
Nécessite le redistribuable Visual C++ 2015-2022 x64, sinon le serveur se ferme en boucle.
Le moteur et les lexiques vivent dans un autre dépôt, msime.

## Ce que ce n'est pas
Pas un clavier multiplateforme : macOS, iOS et Linux ont des projets distincts.

## Alternatives
- weasel : autre méthode de saisie Windows open source.
- PIME : autre référence Windows citée.

## Pour toi
À ignorer, sauf besoin de saisir le chinois, car aucun apport à un travail data ou IA.

