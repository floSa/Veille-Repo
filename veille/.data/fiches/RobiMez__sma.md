---
schema: 1
depot: RobiMez/sma
source_readme_sha: bd79f200c9093b57
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [Node, service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# RobiMez/sma

> **Application web de messages anonymes** en SvelteKit et MongoDB, avec instance en ligne.

## Le problème
Recevoir des messages anonymes demande sinon de confier ses données à un service fermé.

## Ce que ça fait vraiment
Envoi et réception de messages anonymes avec filtre de grossièretés activable. Des pages SvelteKit appellent une API, un contrôleur enregistre via des schémas MongoDB. Des fichiers nginx et systemd servent au déploiement.

## Comment c'est branché
```mermaid
flowchart TD
  RT["src/routes"] --> LIB["src/lib/api.ts"]
  LIB --> CT["message.controller.ts"]
  SJ["server.js"] --> CT
  CT --> MD["src/models"]
  NG["nginx-sma.conf"] --> SJ
  TE["tests/test.ts"] --> RT
```

## Essayer
```bash
git clone https://github.com/RobiMez/sma.git
cd sma
pnpm i
pnpm dev
```
Créer d'abord `.env` avec `SECRET_MONGO_URI` ; l'application écoute sur `localhost:5340`.

## Coût et pièges
Il faut une base MongoDB. La modération se limite au filtre annoncé ; une ouverture publique expose aux abus.

## Ce que ce n'est pas
Ce n'est pas une messagerie chiffrée : aucun chiffrement de bout en bout n'est documenté, et l'anonymat technique n'est pas détaillé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : petit projet web sans composant data ou IA, utile au mieux comme exemple SvelteKit.

