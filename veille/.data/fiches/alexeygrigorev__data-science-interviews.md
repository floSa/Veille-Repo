---
schema: 1
depot: alexeygrigorev/data-science-interviews
source_readme_sha: 107c59a8bb7092c9
ecrite_le: 2026-12-22
nature: liste
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: []
verdict: surveiller
---

# alexeygrigorev/data-science-interviews

> **Questions d'entretien data science avec réponses communautaires**, pour candidats et recruteurs.

## Le problème
Préparer un entretien sans liste structurée laisse des trous dans la théorie comme dans la pratique.

## Ce que ça fait vraiment
`theory.md` couvre modèles linéaires, arbres, réseaux de neurones ; `technical.md` couvre SQL, Python et code.
`contrib/probability.md` ajoute des probabilités, `awesome.md` des ressources.
Publié en site Jekyll.

## Comment c'est branché
```mermaid
flowchart TD
  RD["README.md"] --> TH["theory.md"]
  RD --> TEC["technical.md"]
  RD --> PRB["contrib/probability.md"]
  RD --> AW["awesome.md"]
  LAY["_layouts/default.html"] --> TH
```

## Essayer
Rien à installer, aucune commande documentée : lire les fichiers Markdown.

## Coût et pièges
Gratuit, CC-BY-4.0 avec attribution.
Les réponses viennent de contributeurs : les vérifier avant de les réciter.

## Ce que ce n'est pas
Ce n'est pas un cours, ni une banque complète.
Certaines questions peuvent rester sans réponse, et le MLOps n'est pas mis en avant.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : bonne révision rapide des bases avant un entretien, à recouper avec une source de référence.

