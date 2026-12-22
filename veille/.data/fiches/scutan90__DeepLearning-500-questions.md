---
schema: 1
depot: scutan90/DeepLearning-500-questions
source_readme_sha: e0eb9065d6e6e075
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft, dernier commit ancien]
verdict: surveiller
---

# scutan90/DeepLearning-500-questions

> **Un recueil en chinois de questions-réponses sur le deep learning, pour entretiens IA.**

## Le problème
Réviser mathématiques, machine learning et vision avant un entretien demande un plan.
Les réponses sont dispersées entre cours et articles.

## Ce que ça fait vraiment
Les chapitres vont des bases mathématiques aux réseaux classiques, à la détection, à la segmentation, à l'optimisation et au déploiement.
Le contenu se lit dans le navigateur grâce à docsify.
Une version anglaise couvre les quatre premiers chapitres. Il existe aussi en livre.

## Comment c'est branché
```mermaid
flowchart TD
  R["README.md et index.html"] --> C1["ch01 à ch04"]
  C1 --> C8["ch08 détection"]
  C1 --> C9["ch09 segmentation"]
  C8 --> C13["ch13 optimisation"]
  C13 --> C18["ch17-18 déploiement"]
```

## Essayer
Aucune commande documentée : on lit les chapitres.

## Coût et pièges
La lecture est gratuite ; le livre imprimé est vendu sur JD.
Le texte est en chinois et le dernier push date de juin 2024.

## Ce que ce n'est pas
Pas un cours à jour sur les LLM : le plan est centré sur CNN, RNN, GAN et la vision.
Ce n'est pas un code exécutable.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller comme aide-mémoire sur les fondamentaux si tu lis le chinois ; trop daté sur l'IA générative pour être une référence principale.

