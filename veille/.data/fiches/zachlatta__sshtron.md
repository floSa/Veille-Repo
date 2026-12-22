---
schema: 1
depot: zachlatta/sshtron
source_readme_sha: 5c93cefce084340c
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [dernier commit ancien, mainteneur unique]
verdict: ignorer
---

# zachlatta/sshtron

> **Jeu multijoueur** de motos lumineuses jouable dans un terminal par SSH, pour le divertissement.

## Le problème
Jouer à plusieurs sans installer de client : un terminal avec SSH suffit.

## Ce que ça fait vraiment
On se connecte en SSH et on entre dans une partie ; on dirige avec WASD ou les touches vim.
Sept couleurs au choix via le nom d'utilisateur SSH, attribuées au hasard si la couleur est prise.
Projet réalisé en environ 20 heures lors d'un hackathon, comme l'avoue l'auteur.

## Comment c'est branché
```mermaid
flowchart TD
  MOD["go.mod"] --> MAIN["main.go serveur SSH"]
  MAIN --> GAME["game.go"]
  DF["Dockerfile"] --> MAIN
  SNAP["snapcraft.yaml"] --> MAIN
  SH["sshtron.sh"] --> MAIN
```

## Essayer
```bash
ssh sshtron.zachlatta.com
ssh-keygen -t rsa -f id_rsa
docker build -t sshtron .
docker run -t -d -p 2022:2022 --restart always --name sshtron sshtron
```

## Coût et pièges
Gratuit. Le serveur public n'est pas garanti ; le README conseille de corriger CVE-2016-0777 sur ton client SSH.
Ne pas utiliser les flèches du clavier.

## Ce que ce n'est pas
Pas un produit entretenu : dernier push en 2023 et qualité de code annoncée comme approximative.
Pas un outil de travail.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer : amusant comme exemple de serveur SSH en Go, sans utilité pour la data ou l'IA.

