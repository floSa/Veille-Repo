---
schema: 1
depot: google-deepmind/superhuman
source_readme_sha: fda348b791b09368
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# google-deepmind/superhuman

> **Jeux d'évaluation et sorties de raisonnement mathématique de DeepMind, pour chercheurs en IA.**

## Le problème
Mesurer le raisonnement mathématique d'un modèle demande des problèmes difficiles et des corrections humaines de référence.

## Ce que ça fait vraiment
IMO Bench fournit 400 problèmes à réponse courte, 60 problèmes de preuve et 1000 notations humaines.
Aletheia publie prompts et sorties d'un agent de recherche mathématique.
Le dépôt contient aussi des preuves Lean, dont FutureMath, et renvoie vers AlphaGeometry.

## Comment c'est branché
```mermaid
flowchart TD
  AB["answerbench.csv"] --> LB["LEAN-IMO-Bench"]
  PB["proofbench.csv"] --> LB
  GB["gradingbench.csv"] --> AR["aletheia/README.md"]
  AR --> TX["Erdos/Erdos.tex"]
  LK["lakefile.toml"] --> EH["ErdosHajnal/Proof.lean"]
```

## Essayer
Aucune commande documentée : les fichiers CSV et LaTeX se lisent directement.

## Coût et pièges
Gratuit. Évaluer un modèle sur ces jeux coûte des appels d'inférence à ta charge.

## Ce que ce n'est pas
Ce n'est pas le code de l'agent Aletheia ni un banc d'évaluation exécutable : des données, des sorties et des preuves. L'agent repose sur Gemini Deep Think.

## Alternatives
- google-deepmind/alphageometry : système de géométrie de la même équipe.
- google-deepmind/alphageometry2 : sa version suivante.

## Pour toi
À surveiller pour évaluer le raisonnement d'un LLM, IMO-GradingBench étant utile pour calibrer un juge automatique.

