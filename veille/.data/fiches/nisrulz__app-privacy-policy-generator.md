---
schema: 1
depot: nisrulz/app-privacy-policy-generator
source_readme_sha: 032d7f5ed3c442dd
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft]
verdict: surveiller
---

# nisrulz/app-privacy-policy-generator

> **Assistant web** générant politiques de confidentialité et conditions d'usage, pour développeurs d'applications.

## Le problème
Rédiger une politique de confidentialité avant publication est fastidieux pour un petit éditeur.

## Ce que ça fait vraiment
Un formulaire collecte les données traitées et produit un texte (Simple, No Tracking ou RGPD), avec mention de l'IA, de l'âge et de la localisation. Export HTML ou Markdown, fonctionne hors ligne en PWA.

## Comment c'est branché
```mermaid
flowchart TD
  T["src/tpl/page.html"] --> P["public/index.html"]
  L["src/locales/en.json"] --> P
  Y["thirdpartyservices.yml"] --> J["src/js/main.js"]
  G["privacy-gdpr.html"] --> J
  J --> P
  P --> W["tests/wizard-flow.spec.ts"]
```

## Essayer
```bash
make format
make check
make serve
```

## Coût et pièges
Gratuit. Construire en local demande Go 1.27 ou plus.

## Ce que ce n'est pas
Pas un conseil juridique : le texte suit un gabarit et doit être relu. La conformité réelle dépend de tes traitements.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Surveiller : brouillon rapide pour publier un prototype, à faire valider avant tout usage sérieux.

