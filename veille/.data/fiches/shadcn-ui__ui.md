---
schema: 1
depot: shadcn-ui/ui
source_readme_sha: bb0869848a2063e4
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [matière insuffisante]
verdict: surveiller
---

# shadcn-ui/ui

> **Composants d'interface** copiés dans son projet, pour bâtir sa propre bibliothèque de composants.

## Le problème
Les bibliothèques de composants figées se personnalisent mal ; tout réécrire coûte du temps.

## Ce que ça fait vraiment
Une CLI copie, adapte et migre le code des composants dans le projet cible à partir d'un registre JSON.
Un site Next.js sert la documentation, les aperçus et le registre.
Le README ne dit rien de plus ; ces points viennent de l'analyse du code.

## Comment c'est branché
```mermaid
flowchart TD
  cli["index.ts"] --> add["add.ts"]
  add --> resolver["resolver.ts"]
  resolver --> registry["public/r : index.json"]
  add --> mutator["add-components.ts"]
  mutator --> project["Projet utilisateur"]
```

## Essayer
Aucune commande documentée dans le README : il renvoie à ui.shadcn.com/docs.

## Coût et pièges
Gratuit sous MIT. Le code copié devient le tien : les mises à jour ne se propagent pas par une simple montée de version.

## Ce que ce n'est pas
Pas une dépendance classique qu'on importe, ni un outil pour Python. Un projet web JavaScript est nécessaire.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
Utile le jour où un prototype IA quitte Streamlit pour un front React ; en attendant, rien à faire.

