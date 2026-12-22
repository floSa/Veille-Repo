---
schema: 1
depot: ietf-wg-aipref/drafts
source_readme_sha: 6940e8c9dfe1e143
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: fondation
alertes: [licence à vérifier]
verdict: surveiller
---

# ietf-wg-aipref/drafts

> **Brouillons IETF sur les préférences d'usage des contenus** par l'IA, pour éditeurs et collecteurs.

## Le problème
Les auteurs manquent d'un moyen commun pour exprimer si leurs contenus peuvent servir à entraîner des modèles.

## Ce que ça fait vraiment
Définit un vocabulaire de termes et leur sens.
Décrit comment écrire des préférences et les transmettre aux collecteurs.
Deux sources Markdown compilées en HTML et en texte.

## Comment c'est branché
```mermaid
flowchart TD
  VOCAB["draft-ietf-aipref-vocab.md"] --> MAKE["Makefile"]
  ATTACH["draft-ietf-aipref-attach.md"] --> MAKE
  MAKE --> OUT["HTML et texte"]
  CONTRIB["CONTRIBUTING.md"] --> README["README.md"]
  README --> OUT
```

## Essayer
```sh
make
```

## Coût et pièges
Des outils de rédaction IETF sont à installer. La discussion de fond passe par la liste de diffusion.

## Ce que ce n'est pas
Ce n'est pas une norme adoptée : ce sont des brouillons.
Ce n'est pas un mécanisme technique de blocage.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : si tu collectes des données web pour entraîner des modèles, ces signaux pourraient devenir à respecter.

