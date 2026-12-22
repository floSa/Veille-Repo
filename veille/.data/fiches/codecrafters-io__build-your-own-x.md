---
schema: 1
depot: codecrafters-io/build-your-own-x
source_readme_sha: 895a9e99d3964faf
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence non déclarée]
verdict: surveiller
---

# codecrafters-io/build-your-own-x

> **Index de tutoriels** pour reconstruire soi-même des technologies, destiné aux développeurs qui apprennent.

## Le problème
Utiliser un outil n'apprend pas comment il fonctionne. Les guides pour le réimplémenter sont dispersés sur le web et difficiles à trier par sujet.

## Ce que ça fait vraiment
Un README qui classe des guides externes pas à pas par technologie : base de données, Git, Docker, shell, réseau de neurones, modèle de langage, diffusion, RAG, et d'autres.
Chaque entrée indique le langage utilisé et parfois le format vidéo.
Aucun code exécutable dans le dépôt, d'après l'architecture décrite.

## Comment c'est branché
```mermaid
flowchart TD
  learner(("Learner")) -->|parcourt| catalog["README.md"]
  catalog --> ai["AI Model"]
  catalog --> nn["Neural Network"]
  catalog --> db["Database"]
  catalog --> search["Search Engine"]
  ai --> guides["External guides"]
  db --> guides
```

## Essayer
Aucune commande documentée : on ouvre le README et on suit un lien.

## Coût et pièges
Gratuit. Les guides sont hébergés ailleurs : leur qualité, leur fraîcheur et la validité des liens varient.

## Ce que ce n'est pas
Ce n'est ni un cours structuré ni une bibliothèque de code. Aucune licence n'est déclarée, donc la réutilisation du contenu n'est pas autorisée explicitement.

## Alternatives
Aucun dépôt alternatif comparable nommé dans le README.

## Pour toi
À garder en favori : les parties réseau de neurones, LLM et RAG donnent des exercices pour comprendre ce que tu utilises déjà en boîte noire.

