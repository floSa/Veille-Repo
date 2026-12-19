---
schema: 1
depot: llnut/dnf
source_readme_sha: b4d2c0390eb3b0f4
ecrite_le: 2026-12-19
nature: outil
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# llnut/dnf

> Images Docker d'un serveur privé du jeu Dungeon & Fighter (versions taïwanaises modifiées), déployables par variables d'environnement.

## Le problème
Monter à la main un serveur de jeu historique (passerelle, base MySQL, canaux) est long et fragile.

## Ce que ça fait vraiment
Un conteneur regroupe serveur de jeu, base de données et passerelle de connexion, sur Debian 13, Alma 9, Ubuntu 26 ou CentOS 7. Il gère plusieurs versions du jeu, des tâches planifiées (sauvegardes, nettoyage), HTTPS optionnel et une procédure de bascule depuis CentOS 7 avec `db-tool`. Les clients se récupèrent via un lien Baidu.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[dnf-launcher.exe client] --> B[dnf-gate-server :5505]
  B --> C[Canaux df_game_r]
  C --> D[(MySQL 5.7)]
  E[s6-rc services] --> B
  E --> C
```

## Essayer
```bash
mkdir -p /data/log /data/mysql /data/data
docker run -d -e PUBLIC_IP=x.x.x.x -e DNF_DB_ROOT_PASSWORD=88888888 -e GATE_AES_KEY=<clé> llnut/dnf:debian13-qf1031-dc-latest
docker logs dnf
```
La commande complète du README ajoute volumes, ports et `--shm-size=1g`.

## Coût et pièges
Mémoire importante (le serveur peut être tué par manque de RAM), swap conseillé. Docker 29 exige un profil seccomp compatible. Ports UDP et TCP multiples à ouvrir. Le mot de passe d'exemple doit être changé.

## Ce que ce n'est pas
Un serveur privé d'un jeu commercial : le README demande de l'utiliser pour l'étude seulement, pas pour ouvrir un serveur public. Pas de licence du jeu ni des PVF fournis. Documentation en chinois.

## Alternatives
- 1995chen/dnf : projet d'origine dont celui-ci dérive, avec variables et ports différents.

## Pour toi
À ignorer : serveur de jeu sans rapport avec la data, l'IA ou le MLOps, et risque juridique lié au jeu.

