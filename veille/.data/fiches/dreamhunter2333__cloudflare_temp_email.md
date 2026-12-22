---
schema: 1
depot: dreamhunter2333/cloudflare_temp_email
source_readme_sha: 0952f2f5d44d1a8b
ecrite_le: 2026-12-22
nature: service
deploiement: autre
prerequis: [compte à créer, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS]
verdict: surveiller
---

# dreamhunter2333/cloudflare_temp_email

> **Messagerie temporaire** auto-hébergée sur les services gratuits de Cloudflare, avec interface web.

## Le problème
Tester des inscriptions ou des envois d'e-mails avec sa vraie adresse pollue la boîte et expose ses données.

## Ce que ça fait vraiment
Un Worker reçoit le courrier, l'analyse en Rust WASM et le stocke dans D1.
Interface Vue, console d'administration, bot Telegram et proxy SMTP/IMAP en Python.
Extraction des codes de vérification par Workers AI, envoi avec DKIM, webhooks.
Un skill permet à un agent IA de consommer les messages.

## Comment c'est branché
```mermaid
flowchart TD
  FE["frontend/App.vue"] --> API["mails_api/index.ts"]
  WK["worker.ts"] --> EM["email/index.ts"]
  EM --> WASM["mail-parser-wasm"]
  EM --> DB["db/schema.sql D1"]
  API --> DB
  PX["smtp_proxy_server"] --> API
```

## Essayer
Aucune commande de déploiement dans le README : voir la documentation de déploiement liée.

## Coût et pièges
Compte Cloudflare et domaine nécessaires ; la gratuité dépend de ses quotas. Documentation surtout en chinois.
L'auteur réserve le projet à l'apprentissage et à l'usage personnel.

## Ce que ce n'est pas
Pas un serveur de messagerie complet indépendant de Cloudflare.
À exposer avec limites de débit et Turnstile pour éviter les abus.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller pour donner à des agents ou tests une boîte jetable que tu contrôles.

