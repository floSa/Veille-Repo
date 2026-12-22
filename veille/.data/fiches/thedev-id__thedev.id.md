---
schema: 1
depot: thedev-id/thedev.id
source_readme_sha: f9d2ad7186fcc306
ecrite_le: 2026-12-22
nature: service
deploiement: SaaS
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, dernier commit ancien, dépend d'un SaaS]
verdict: ignorer
---

# thedev-id/thedev.id

> **Service** de sous-domaines gratuits pour les sites statiques des développeurs.

## Le problème
Un site GitHub Pages n'a pas d'adresse personnelle sans acheter un domaine.

## Ce que ça fait vraiment
On ajoute son sous-domaine à `subdomains.json` par pull request ; un enregistrement CNAME pointe ensuite vers sa page.

## Comment c'est branché
```mermaid
flowchart TD
  C["contributeur"] --> PR["pull request"]
  PR --> J["subdomains.json"]
  PK["package.json tri"] --> J
  J --> D["enregistrement CNAME"]
  D --> G["GitHub Pages"]
```

## Essayer
```bash
npm install
npm run sort
```

## Coût et pièges
Demande un compte GitHub et une étoile. 448 issues ouvertes et plus d'un an sans push : les demandes risquent d'attendre.

## Ce que ce n'est pas
Ni un hébergeur ni un nom de domaine à toi : il peut disparaître.

## Alternatives
is-a.dev : service similaire cité.
js.org : pour les projets JavaScript.
Open Domains : autre service cité.

## Pour toi
À ignorer : dépôt au ralenti, mieux vaut une alternative active ou ton propre domaine.

