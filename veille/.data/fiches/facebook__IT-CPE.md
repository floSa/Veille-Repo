---
schema: 1
depot: facebook/IT-CPE
source_readme_sha: a8e641aae694ae8a
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [matière insuffisante]
verdict: ignorer
---

# facebook/IT-CPE

> Cookbooks Chef de Facebook pour gérer une flotte de postes macOS, Windows et Linux.

## Le problème
Configurer des milliers de postes à la main est ingérable et produit des écarts.

## Ce que ça fait vraiment
`cpe_init` orchestre des cookbooks dédiés à Munki, aux profils, à Chrome ou AppLocker.
Des helpers partagés factorisent la logique.
Les dossiers `legacy` et `pantri` gardent d'anciens outils Python.

## Comment c'est branché
```mermaid
flowchart TD
  INIT["cpe_init/recipes/default.rb"] --> MUN["cpe_munki"]
  INIT --> PRO["cpe_profiles"]
  INIT --> CHR["cpe_chrome"]
  INIT --> APL["cpe_applocker"]
  MUN --> HLP["cpe_helpers.rb"]
  HLP --> FBH["fb_helpers"]
```

## Essayer
Aucune commande documentée.

## Coût et pièges
Il faut une infrastructure Chef et des compétences Ruby. La compatibilité vise les dernières versions publiques des systèmes.

## Ce que ce n'est pas
Ce n'est pas une solution clé en main : les cookbooks reflètent les besoins de Facebook et demandent adaptation.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : gestion de parc informatique, distincte du déploiement de modèles ou de pipelines.

