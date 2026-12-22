---
schema: 1
depot: develop202/migu_video
source_readme_sha: 85018d0334c3f0bc
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique]
verdict: ignorer
---

# develop202/migu_video

> **Service Node** produisant une liste de chaînes Migu Video pour lecteurs IPTV.

## Le problème
Regarder les chaînes Migu dans un lecteur IPTV demande des adresses de lecture qui expirent.

## Ce que ça fait vraiment
Récupère la liste des chaînes et calcule les adresses de lecture.
Produit `interface.txt` et le guide `playback.xml`.
Servi par `app.js` ou régénéré périodiquement, avec options de qualité.

## Comment c'est branché
```mermaid
flowchart TD
  CFG["config.js"] --> APP["app.js"]
  APP --> FL["utils/fetchList.js"]
  FL --> AU["utils/androidURL.js"]
  AU --> DD["utils/ddCalcuURL.js"]
  FL --> IT["interface.txt"]
  APP --> PB["utils/playback.js"]
```

## Essayer
```bash
docker pull develop767/migu_video:latest
docker run -p 1234:1234 --name migu_video develop767/migu_video
```

## Coût et pièges
L'auteur prévient que la connexion à un compte entraîne son bannissement. Une IP de Chine continentale est requise.
Les droits sur les contenus ne sont pas détenus par le dépôt.

## Ce que ce n'est pas
Ce n'est pas un service officiel de Migu.
Ce n'est pas utilisable hors de Chine sans difficulté.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car le risque juridique et de compte est réel et l'usage n'a aucun lien avec la data.

