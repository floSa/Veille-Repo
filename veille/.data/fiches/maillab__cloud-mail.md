---
schema: 1
depot: maillab/cloud-mail
source_readme_sha: 1283cb5002790e32
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: communauté
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# maillab/cloud-mail

> **Messagerie sans serveur** sur Cloudflare, pour créer ses boîtes sur un domaine personnel.

## Le problème
Héberger un serveur de messagerie coûte et se maintient difficilement.

## Ce que ça fait vraiment
Un Worker Hono reçoit les courriels et stocke dans D1, les pièces jointes dans R2, le cache dans KV.
L'envoi passe par Resend, une interface Vue 3 gère boîtes et rôles.
Des API, la transmission vers Telegram et la reconnaissance de codes via Workers AI sont annoncées.

## Comment c'est branché
```mermaid
flowchart TD
  user["Navigateur"] --> fsrc["mail-vue/src"]
  fsrc --> bidx["mail-worker/src/index.js"]
  bidx --> bsrc["api, service, dao, email"]
  bsrc --> d1["D1"]
  bsrc --> r2["R2"]
  bsrc --> kv["KV"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie vers une documentation de déploiement.

## Coût et pièges
Domaine, compte Cloudflare et compte Resend pour l'envoi. Des quotas s'appliquent ; les tarifs ne sont pas précisés.

## Ce que ce n'est pas
Pas un serveur IMAP ou SMTP classique.
La délivrabilité des envois dépend d'un prestataire tiers.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un webmail Cloudflare n'aide pas un travail data ou IA, sauf besoin ponctuel d'adresses de test.

