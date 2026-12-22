---
schema: 1
depot: stripe-samples/accept-a-payment
source_readme_sha: d7896df5d886fb25
ecrite_le: 2026-12-22
nature: app
deploiement: autre
prerequis: [clé d'API, compte à créer, service tiers]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# stripe-samples/accept-a-payment

> **Exemples d'intégration de paiement** Stripe sur le web, pour développeurs qui démarrent.

## Le problème
Choisir entre les API de Stripe et les câbler correctement n'est pas évident au premier essai.

## Ce que ça fait vraiment
Quatre intégrations : page Checkout hébergée, Elements avec Checkout Sessions, Payment Element et flux sur mesure.
Chacune a un client et un serveur, en plusieurs langages.
Des tests rspec et Playwright et des Dev Containers les accompagnent.

## Comment c'est branché
```mermaid
flowchart TD
  envx[".env.example"] --> cserver["custom-payment-flow/server"]
  custom["custom-payment-flow"] --> cclient["custom-payment-flow/client"]
  custom --> cserver
  cclient --> cserver
  spec["spec"] --> custom
  pw["playwright"] --> cclient
  devc[".devcontainer"] --> cserver
```

## Essayer
```bash
stripe login
stripe samples create accept-a-payment
export STRIPE_PUBLISHABLE_KEY=pk_test_...
export STRIPE_SECRET_KEY=sk_test_...
```

## Coût et pièges
Compte Stripe et clés requis ; Stripe prélève des frais sur les paiements réels. Codespaces est facturé.
Lancer `stripe login` avant de créer l'exemple.

## Ce que ce n'est pas
Ce sont des démonstrations pédagogiques, pas un module de paiement prêt à déployer.
Elles ne fonctionnent qu'avec Stripe.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer sauf besoin ponctuel d'encaisser, car l'intégration de paiement ne relève pas de la data.

