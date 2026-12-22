---
schema: 1
depot: alphagov/govuk-frontend
source_readme_sha: 29e9c6bb8dd74aaf
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# alphagov/govuk-frontend

> **Composants d'interface du design system britannique**, pour les services publics en ligne.

## Le problème
Chaque service administratif qui refait boutons et formulaires dégrade la cohérence et l'accessibilité.

## Ce que ça fait vraiment
Fournit composants Nunjucks, Sass et JavaScript, installables par npm ou par copie de fichiers précompilés. Aide à atteindre le niveau AA de WCAG 2.2. Maintenu par le Government Digital Service.

## Comment c'est branché
```mermaid
flowchart TD
  P["package.json"] --> GF["packages/govuk-frontend"]
  P --> RV["govuk-frontend-review"]
  RV --> T["shared/tasks"]
  RV --> H["shared/helpers"]
  GF --> S["tests/sass-tests"]
  GF --> B["bundler-integrations"]
```

## Essayer
Aucune commande écrite dans le README : il renvoie vers le guide d'installation par npm ou par fichiers précompilés.

## Coût et pièges
Gratuit. Suivre les nouvelles versions. L'accessibilité reste à vérifier sur votre service, surtout si vous modifiez les composants, et le JavaScript fourni est attendu.

## Ce que ce n'est pas
Pas un kit générique : il porte l'identité GOV.UK. Ni React ni Vue d'après le README.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer sauf contrat avec un service public britannique : style lié à cette administration, sans usage pour des interfaces data.

