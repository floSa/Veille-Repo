---
schema: 1
depot: dtnewman/burn-baby-burn
source_readme_sha: a8ffc5196dead43b
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: payant
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# dtnewman/burn-baby-burn

> **Script satirique** qui consomme volontairement des jetons Claude Code ou Codex.

## Le problème
Il n'y en a pas de réel : le projet moque les classements internes fondés sur la consommation de jetons.

## Ce que ça fait vraiment
La commande `burn` reçoit un nombre de jetons et appelle Claude Code ou Codex jusqu'à les dépenser. Le choix du modèle et du backend est possible, et un fichier de tarifs sert au backend Codex.

## Comment c'est branché
```mermaid
flowchart TD
  IS["install.sh"] --> BU["bin/burn"]
  RT["bin/codex_rates.sh"] --> BU
  BU --> CC["Claude Code"]
  BU --> CX["Codex"]
```

## Essayer
```bash
curl -fsSL https://raw.githubusercontent.com/dtnewman/burn-baby-burn/main/install.sh | bash
burn 10000
burn 50000 --model haiku
burn 50000 --backend codex
```

## Coût et pièges
Chaque exécution consomme réellement votre quota ou votre facture. Demande `jq` et un outil déjà authentifié.

## Ce que ce n'est pas
Pas un outil de test de charge ni de mesure de productivité. L'offre « entreprise » est une blague.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car il gaspille de l'argent et de l'énergie sans rien mesurer d'utile.

