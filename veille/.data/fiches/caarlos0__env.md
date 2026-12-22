---
schema: 1
depot: caarlos0/env
source_readme_sha: 2785c744c9e13927
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# caarlos0/env

> **Bibliothèque Go** qui remplit une structure à partir des variables d'environnement.

## Le problème
Lire et convertir chaque variable d'environnement à la main produit un code répétitif et des oublis de valeurs obligatoires.

## Ce que ça fait vraiment
Lit des étiquettes de structure (`env`, `envDefault`, `envPrefix`) et convertit les valeurs avec `Parse` ou `ParseAs`. Gère les champs requis, la lecture depuis un fichier, l'expansion, la suppression après usage et des analyseurs personnalisés. Considérée comme complète par l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  ENV["Variables d'environnement"] --> TM["env_tomap.go"]
  TM --> EN["env.go"]
  EN --> ER["error.go"]
  EN --> S["Structure de configuration"]
  ET["env_test.go"] --> EN
```

## Essayer
```bash
go get github.com/caarlos0/env/v11
```

## Coût et pièges
Gratuit, besoin de Go. Les champs non exportés sont ignorés. Une variable définie mais vide retombe sur `envDefault`, y compris avec `required` ou `notEmpty`.

## Ce que ce n'est pas
Ce n'est pas un gestionnaire de configuration multi-sources ni un coffre à secrets. Plus de nouvelles fonctions attendues.

## Alternatives
Aucune nommée dans le README ; envdoc est un outil compagnon de documentation.

## Pour toi
Sans objet en Python, où pydantic-settings joue ce rôle ; à retenir seulement si tu écris un service en Go.

