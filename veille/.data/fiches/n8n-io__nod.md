---
schema: 1
depot: n8n-io/nod
source_readme_sha: e675860977547329
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [clé d'API]
cout: clé d'API à ta charge
maturite: expérimental
gouvernance: entreprise
alertes: [télémétrie, dépend d'un SaaS]
verdict: surveiller
---

# n8n-io/nod

> Agent personnel local qui accomplit des tâches sur de vrais sites web, avec accord avant d'agir.

## Le problème
Relancer des factures, préparer des appels ou résilier des essais sur des sites réels est répétitif, et un agent autonome sans garde-fou est risqué.

## Ce que ça fait vraiment
Un serveur local (runtime Pi) pilote un Chromium en conteneur et un espace de travail Linux, avec mémoire visible et modifiable, coffre pour les mots de passe et planification. Le serveur vérifie chaque action contre tes règles avant exécution ; le reste attend ton accord. Le modèle est au choix (OpenAI, Anthropic, Gemini, Ollama, etc.).

## Comment c'est branché
```mermaid
flowchart TD
  WEB["src/web interface React"] --> SRV["src/server comptes et accès"]
  SRV --> PRV["src/providers intégrations"]
  SRV --> RUN["src/runtime exécution navigateur"]
  SHR["src/shared types communs"] --> SRV
  DSK["desktop/main application bureau"] --> SRV
  EV["evals/src évaluations"] --> RUN
```

## Essayer
```bash
git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start
```

## Coût et pièges
Modèle facturé directement par ton fournisseur (ou abonnement ChatGPT Plus/Pro), avec plafond mensuel affiché. Depuis les sources : Node.js 24.21+, pnpm et Docker. Les connexions aux apps passent par un service hébergé par n8n et des données d'usage sont partagées par défaut (désactivable).

## Ce que ce n'est pas
Pas l'assistant IA de n8n. La vérification de sécurité repose sur le jugement d'un modèle : Claude Haiku 5.5 a laissé passer 8 actions dangereuses sur 240 décisions (chiffres du README). Les schedules ne tournent pas ordinateur fermé.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À surveiller : bon exemple d'agent avec politique côté serveur, mais encore un aperçu de recherche, avec télémétrie active par défaut.

