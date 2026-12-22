---
schema: 1
depot: sunnypatell/ats-screener
source_readme_sha: 4a58752a48b085cb
ecrite_le: 2026-12-22
nature: app
deploiement: npm
prerequis: [clé d'API, Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# sunnypatell/ats-screener

> **Application web qui simule la notation d'un CV par six logiciels de recrutement.**

## Le problème
Les vérificateurs de CV donnent un score unique inventé, souvent derrière un paiement.
Or les ATS n'évaluent pas tous de la même façon.

## Ce que ça fait vraiment
Le PDF ou DOCX est lu dans le navigateur ; seul le texte, pseudonymisé côté serveur, part vers un LLM.
Six profils (Workday, Taleo, iCIMS, Greenhouse, Lever, SuccessFactors) notent forme, mots-clés, sections, expérience et formation.
Une offre d'emploi peut cibler l'analyse.

## Comment c'est branché
```mermaid
flowchart TD
  hooks["src/hooks.server.ts"] --> routes["src/routes"]
  routes --> lib["src/lib - logique métier"]
  lib --> fb["firebase.json"]
  fb --> rules["firestore.rules"]
  tests["tests/unit"] --> lib
```

## Essayer
```bash
git clone https://github.com/sunnypatell/ats-screener.git
cd ats-screener
pnpm install
cp .env.example .env
pnpm dev
```

## Coût et pièges
Paliers gratuits Gemini, Groq, Firebase et Vercel, avec quotas ; clé `GEMINI_API_KEY` à fournir.
Autohébergement possible avec Ollama (`OLLAMA_BASE_URL`) ou Active Directory.

## Ce que ce n'est pas
Ce ne sont pas les vrais algorithmes des éditeurs : les scores sont des approximations tirées de sources publiques.
Aucune affiliation avec eux.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour ton métier, mais le repli entre fournisseurs LLM et le remplacement des données personnelles avant envoi valent un coup d'oeil.

