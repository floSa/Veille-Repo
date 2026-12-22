---
schema: 1
depot: barryclark/jekyll-now
source_readme_sha: 5456c10e91482a45
ecrite_le: 2026-12-22
nature: app
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [dernier commit ancien]
verdict: ignorer
---

# barryclark/jekyll-now

> **Modèle de blog Jekyll à forker, hébergé sur GitHub Pages sans rien installer.**

## Le problème
Monter un blog Jekyll demande d'installer Ruby, des gems et de tout configurer avant d'écrire un premier article.

## Ce que ça fait vraiment
On forke, on renomme en `utilisateur.github.io`, on édite `_config.yml` et on écrit en Markdown. GitHub Pages reconstruit le site. Thème responsive, commentaires Disqus, Google Analytics et icônes sociales inclus.

## Comment c'est branché
```mermaid
flowchart TD
  cfg["_config.yml"] --> def["_layouts/default.html"]
  post["_posts/*.md"] --> pl["_layouts/post.html"]
  pl --> def
  about["about.md"] --> page["_layouts/page.html"]
  page --> def
  def --> style["style.scss"]
```

## Essayer
```bash
gem install github-pages
git clone https://github.com/yourusername/yourusername.github.io.git
jekyll serve
```

## Coût et pièges
Compte GitHub requis, hébergement gratuit. Besoin de Ruby seulement pour le travail local. Le README cite Jekyll 2.0 et des avis de 2016 ; dernier push en août 2024.

## Ce que ce n'est pas
Pas un générateur de site : c'est un gabarit. Pas conçu pour une documentation technique structurée.

## Alternatives
- Hyde : autre thème forkable cité.
- Lanyon : autre thème forkable cité.
- Minimal Mistakes : thème plus riche cité.

## Pour toi
À ignorer : le gabarit est vieillissant, ne le prends que pour un blog jetable sans outillage.

