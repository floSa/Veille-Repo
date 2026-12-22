---
schema: 1
depot: cli-guidelines/cli-guidelines
source_readme_sha: df1a8d1f6f0959b0
ecrite_le: 2026-12-22
nature: doc
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: adopter
---

# cli-guidelines/cli-guidelines

> Guide ouvert de conception d'outils en ligne de commande, pour ceux qui en écrivent.

## Le problème
Les CLI écrites au fil de l'eau ont des options incohérentes, des erreurs obscures et des sorties impossibles à enchaîner.

## Ce que ça fait vraiment
Il reprend les principes UNIX et les actualise en recommandations de conception. Le guide se lit sur clig.dev. Ce dépôt en est la source : un fichier Markdown transformé en site par Hugo et publié sur Cloudflare Workers. Une version texte est servie sur `/llms.txt`.

## Comment c'est branché
```mermaid
flowchart TD
  MD["content/_index.md"] --> IX["layouts/index.html"]
  MD --> LL["layouts/index.llmstxt.txt"]
  HG["hugo.toml"] --> BA["baseof.html"]
  BA --> IX
  WR["wrangler.toml"] --> BS["build.sh"]
  BS --> HG
```

## Essayer
Rien à installer pour lire. La seule commande du README concerne le déploiement du site :
```bash
CLOUDFLARE_API_TOKEN=... ./scripts/cloudflare-transform-rule.sh
```

## Coût et pièges
Gratuit. Licence CC-BY-SA : toute réutilisation du texte impose l'attribution et le partage à l'identique.

## Ce que ce n'est pas
Ce n'est ni une bibliothèque ni un linter. Rien ne vérifie automatiquement que votre outil suit les recommandations.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter comme référence : scripts d'entraînement et outils de pipeline sont des CLI, et le `llms.txt` se donne directement à un agent.

