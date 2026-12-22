---
schema: 1
depot: eoao/cloud-mail
source_readme_sha: 1283cb5002790e32
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# eoao/cloud-mail

> **Messagerie auto-déployée** sur Cloudflare Workers, avec plusieurs boîtes sur un domaine.

## Le problème
Héberger son propre courrier demande un serveur et de l'entretien.

## Ce que ça fait vraiment
Reçoit et envoie des courriels (envoi via Resend), pièces jointes dans R2, données dans D1.
Rôles, administration, statistiques, API de création d'utilisateurs, relais vers Telegram.
Workers AI repère les codes de vérification.

## Comment c'est branché
```mermaid
flowchart TD
  APP["App.vue"] --> API["email-api.js"]
  API --> ES["email-service.js"]
  ES --> RS["resend-service.js"]
  ES --> AT["att-service.js"]
  AT --> R2[("R2")]
  IN["email.js entrant"] --> TG["telegram-service.js"]
```

## Essayer
Aucune commande documentée dans le README ; il renvoie à la documentation de déploiement.

## Coût et pièges
Un domaine, un compte Cloudflare et un compte Resend ; quotas des offres gratuites à surveiller. Documentation surtout en chinois.

## Ce que ce n'est pas
Pas indépendant de Cloudflare.
La création de comptes par API impose de limiter les abus.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : messagerie personnelle, sans apport pour la data ou le MLOps.

