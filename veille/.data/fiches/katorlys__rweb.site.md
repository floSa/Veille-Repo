---
schema: 1
depot: katorlys/rweb.site
source_readme_sha: 2a9bab6dbdaf42ed
ecrite_le: 2026-12-22
nature: service
deploiement: rien à installer
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# katorlys/rweb.site

> **Sous-domaines gratuits** en rweb.site, obtenus par pull request, pour sites et projets open source.

## Le problème
Payer un nom de domaine pour un petit projet incertain n'est pas toujours justifié.

## Ce que ça fait vraiment
On ajoute une entrée CNAME dans `records.json` puis on ouvre une pull request.
La fusion est annoncée sous trois jours, le DNS actif en 1 à 10 minutes.
`.mergify.yml` automatise la fusion. Seuls les enregistrements CNAME sont acceptés.
Le domaine est acquis pour dix ans, renouvellement prévu.

## Comment c'est branché
```mermaid
flowchart TD
  A["README.md"] --> D["records.json"]
  B["Terms-of-Service.md"] --> D
  F[".mergify.yml"] --> D
  D --> E["CNAME"]
  E --> G["index.html"]
```

## Essayer
Aucune commande : mettre une étoile, forker, ajouter `"xxx": "your-site.vercel.app"` dans `records.json`, ouvrir une pull request.

## Coût et pièges
Gratuit, compte GitHub requis. À partir du second sous-domaine, le projet doit avoir au moins 5 étoiles.
La continuité dépend d'un particulier et du DNS offert par Gcore.

## Ce que ce n'est pas
Pas un hébergement : uniquement une redirection DNS.
Aucune garantie contre le retrait en cas de violation des conditions.

## Alternatives
- github.io : sous-domaine gratuit fourni avec GitHub Pages, cité par l'auteur.

## Pour toi
Surveiller : pratique pour une démo ou un projet personnel, à éviter pour tout service qui compte.

