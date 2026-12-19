---
schema: 1
depot: leacho73/panalume
source_readme_sha: a9416a065cc4bdef
ecrite_le: 2026-12-19
nature: app
deploiement: docker
prerequis: [Docker, service tiers]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# leacho73/panalume

> Application Home Assistant pour concevoir dans le navigateur un tableau de bord à disposition libre.

## Le problème
Les tableaux de bord Home Assistant demandent du YAML et une grille rigide, peu adaptés aux tablettes murales.

## Ce que ça fait vraiment
Éditeur visuel où les cartes se placent et se redimensionnent librement, avec barre latérale, vues par utilisateur, mode kiosque, économiseur d'écran et mises à jour en direct. Plus de 80 types de cartes : énergie (Octopus, Tibber, solaire, Predbat), appareils, médias, caméras, calendrier. Tout texte ou style peut être un modèle Home Assistant. Il communique seulement avec ton Home Assistant, sans télémétrie.

## Comment c'est branché
```mermaid
flowchart LR
    A["Navigateur ou tablette"] --> B["Panalume : application Svelte"]
    B --> C["Serveur Panalume"]
    C --> D["Home Assistant"]
    C --> E["Volume /data : tableau de bord"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```sh
docker run -d --name panalume --restart unless-stopped -p 8099:8099 \
  -v panalume:/data \
  -e HA_URL=http://homeassistant.local:8123 \
  -e HA_TOKEN=your-long-lived-token \
  -e PANALUME_PASSWORD=a-password-for-the-dashboard \
  ghcr.io/leacho73/panalume
```

## Coût et pièges
Gratuit, mais il faut une instance Home Assistant et un jeton d'accès longue durée (préférer un utilisateur non administrateur). Ne pas exposer le port sur Internet. L'auteur annonce une bêta jusqu'à la version 1.0.

## Ce que ce n'est pas
Pas un remplaçant de Home Assistant, seulement une interface. Les cartes énergie visent surtout des installations britanniques.

## Alternatives
ha-fusion, dont Panalume s'inspire et dont il sait importer le tableau de bord.

## Pour toi
À ignorer : domotique domestique, sans lien avec un travail data, IA ou MLOps.

