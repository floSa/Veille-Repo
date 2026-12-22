---
schema: 1
depot: invoiceninja/invoiceninja
source_readme_sha: fb1f30f7a0020cb8
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à vérifier]
verdict: ignorer
---

# invoiceninja/invoiceninja

> **Application Laravel de facturation**, hébergée ou auto-hébergée, pour indépendants et petites entreprises.

## Le problème
Devis, factures, paiements et dépenses éparpillés dans des tableurs se suivent mal.

## Ce que ça fait vraiment
API Laravel et portail client : factures, devis, bons de commande, dépenses, rapports, facturation électronique avec Peppol.
Le parcours est middleware, Form Request, contrôleur, dépôt, service, événement puis transformer.
Applications mobiles et de bureau compatibles avec l'auto-hébergement.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> API["HTTP API"]
  API --> CTRL["InvoiceController"]
  CTRL --> SVC["app/Services/Invoice"]
  CTRL --> PDF["HtmlEngine.php"]
  CL["Client"] --> PORTAL["Portail client"]
  PORTAL --> PAY["PaymentController"]
```

## Essayer
```bash
git clone --depth 1 -b v5.11.53 https://github.com/invoiceninja/invoiceninja.git
cp .env.example .env
composer i -o --no-dev
php artisan serve
```

## Coût et pièges
Perdre l'`APP_KEY` rend l'application inutilisable. PHP et base de données à gérer.
Retirer la marque côté client coûte une licence à 40 dollars par an.

## Ce que ce n'est pas
Le code est « source-available » : lire la licence avant revente ou redistribution.
Ce n'est pas une comptabilité complète.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf besoin de facturer en indépendant : c'est un outil de gestion, pas une brique data.

