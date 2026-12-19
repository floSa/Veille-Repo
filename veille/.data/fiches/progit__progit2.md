---
schema: 1
depot: progit/progit2
source_readme_sha: cc3b82115b64207b
ecrite_le: 2026-12-19
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence à vérifier]
verdict: adopter
---

# progit/progit2

> Sources AsciiDoc du livre libre Pro Git, deuxième édition, pour apprendre Git.

## Le problème
Git s'apprend mal par des commandes isolées : il faut un ouvrage de référence complet et à jour.

## Ce que ça fait vraiment
Contient le texte du livre en AsciiDoc : `progit.asc` inclut les chapitres, qui tirent leurs sections des dossiers book. Un Rakefile génère HTML, EPUB, Mobi et PDF. Les traductions sont dans des dépôts séparés. Le livre est lisible en ligne sur git-scm.com/book.

## Comment c'est branché
```mermaid
flowchart TD
  A["progit.asc"] --> B["ch01-getting-started.asc"]
  B --> C["book/01-introduction/sections/"]
  D["Rakefile"] --> A
  E["atlas.json"] --> A
  A --> F["theme/html, pdf, epub"]
```

## Essayer
```bash
bundle install
bundle exec rake book:build
bundle exec rake book:build_html
```

## Coût et pièges
Gratuit. Il faut Ruby et Bundler pour générer les livres (absents de la liste des prérequis). Le README précise qu'on obtient « peut-être » les quatre formats. Licence Creative Commons annoncée, non identifiée par GitHub.

## Ce que ce n'est pas
Pas un outil Git : c'est un livre. Lire en ligne suffit, le dépôt sert à le compiler ou à contribuer.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Adopter : référence gratuite sur Git, utile pour tout travail MLOps ; la lecture en ligne suffit, sans cloner.

