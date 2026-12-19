---
schema: 1
depot: GitHubSecurityLab/gh-secure
source_readme_sha: c408e513c555f545
ecrite_le: 2026-12-19
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: []
verdict: adopter
---

# GitHubSecurityLab/gh-secure

> Extension du CLI GitHub qui active en deux minutes les protections de sécurité d'un dépôt.

## Le problème
Branch protection, secret scanning, Dependabot et CodeQL sont rarement tous activés sur un dépôt open source.

## Ce que ça fait vraiment
Active ou vérifie cinq fonctions : protection de branche, signalement privé de vulnérabilité, secret scanning avec push protection, Dependabot et CodeQL. Mode interactif, `--yes` ou `--dry-run`. La commande `provenance` contrôle les attestations de build des workflows et peut demander un correctif à Copilot.

## Comment c'est branché
```mermaid
flowchart TD
  A["cmd/gh-secure/main.go"] --> B["internal/cmd/root.go"]
  B --> C["internal/cmd/enable.go"]
  B --> D["internal/cmd/status.go"]
  C --> E["internal/security/orchestration.go"]
  E --> F["internal/github/client.go"]
  B --> G["internal/provenance/scan.go"]
```

## Essayer
```bash
gh extension install GitHubSecurityLab/gh-secure
gh secure status
gh secure --yes --dry-run
```

## Coût et pièges
Gratuit pour l'open source, avec `gh` authentifié et droits admin ou maintain sur le dépôt. `provenance assist` consomme ton quota Copilot et envoie le workflow à Copilot. Dépôts privés : licences GitHub Secret Protection ou Code Security possibles.

## Ce que ce n'est pas
Ce n'est pas une garantie de sécurité : il active des garde-fous, il ne corrige pas le code. L'extension livrée en 1.x reste le script Bash ; la version Go est en développement.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter : hygiène de sécurité de tes dépôts ML en une commande, sans changer le code, avec `--dry-run` pour voir avant d'appliquer.

