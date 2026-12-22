---
schema: 1
depot: apu52/METAVERSE
source_readme_sha: b995b33c63902166
ecrite_le: 2026-12-22
nature: liste
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: []
verdict: ignorer
---

# apu52/METAVERSE

> **Recueil de petits projets front-end servant de terrain de contribution aux débutants.**

## Le problème
Les débutants cherchent où faire leurs premières pull requests.
Ils ont besoin de petits projets faciles à modifier.

## Ce que ça fait vraiment
Un site statique liste les projets décrits dans `projectData.json`, rangés dans `Projects/` (calculatrices, horloges, clones).
Un backend Node traite le formulaire de retour et envoie des e-mails.
Le guide détaille le flux fork et PR.

## Comment c'est branché
```mermaid
flowchart TD
  I["index.html"] --> D["projectData.json"]
  D --> P["Projects"]
  A["contact.html"] --> S["backend/server.js"]
  S --> C["backend/controllers"]
  C --> M["feedback.model.js"]
  C --> E["emailService.js"]
```

## Essayer
```bash
git clone https://github.com/apu52/METAVERSE.git
cd METAVERSE
npm install
npm start
docker build -t metaverse .
docker run -d -p 3000:80 --name metaverseee metaverse
```

## Coût et pièges
Gratuit (MIT). Ne pas committer `package.json` ni utiliser `git add .`.
Qualité variable, comme tout recueil de contributions.

## Ce que ce n'est pas
Malgré le nom, ni métavers ni réalité virtuelle.
Ce n'est pas un framework réutilisable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer : des exercices web débutants, sans contenu data ou IA exploitable.

