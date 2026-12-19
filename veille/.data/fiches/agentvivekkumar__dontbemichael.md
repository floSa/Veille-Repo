---
schema: 1
depot: agentvivekkumar/dontbemichael
source_readme_sha: 3c3a4a2f8e634398
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [compte à créer, service tiers]
cout: clé d'API à ta charge
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, télémétrie, dépend d'un SaaS]
verdict: ignorer
---

# agentvivekkumar/dontbemichael

> Application de bureau qui fait tourner une équipe d'agents Claude Code, dirigée par « Michael », pour une petite entreprise.

## Le problème
Un petit patron jongle entre finance, support, ventes et marketing sans moyen de déléguer à des assistants IA qui gardent leur contexte.

## Ce que ça fait vraiment
Chaque membre est un processus Claude Code dans son terminal, avec son dossier, sa mémoire et son rôle. Michael route le travail ; les décisions sensibles (argent, suppressions) vont sur un tableau « Needs you ». Boîtes mail IMAP, Google Calendar et Drive, connecteurs Claude. Tout reste en local.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[Utilisateur] --> B[Michael office manager]
  B --> C[Membres Claude Code]
  C --> D[Hive: dossier de fichiers]
  C --> E[Mailboxes IMAP]
  B --> F[Needs you board]
```

## Essayer
```bash
git clone https://github.com/agentvivekkumar/dontbemichael.git
cd dontbemichael
npm install
npm run dev
```

## Coût et pièges
Plan Claude (le plan Max est conseillé pour un usage continu) ou clé d'API Anthropic. Une fois par semaine, l'application envoie nom, ville et type d'entreprise à PostHog ; rapports de plantage automatiques. Sous Windows, les commandes shell ne sont pas restreintes aux dossiers.

## Ce que ce n'est pas
Pas un outil de développement : il vise la gestion d'une petite entreprise. Pas d'Outlook ni de Microsoft 365. Interface en anglais seulement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : produit grand public pour dirigeants de TPE, avec télémétrie imposée et sans apport pour un profil data / IA / MLOps, hors la pratique de coordination multi-agents.

