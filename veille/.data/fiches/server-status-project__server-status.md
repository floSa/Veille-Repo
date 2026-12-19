---
schema: 1
depot: server-status-project/server-status
source_readme_sha: 2116b2a692064a59
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [archivé]
verdict: ignorer
---

# server-status-project/server-status

> Page d'état de serveurs en PHP, installable sur un hébergement mutualisé, sans JavaScript.

## Le problème
Publier une page d'état propre sans louer un serveur dédié ni installer une pile lourde.

## Ce que ça fait vraiment
Tu déposes les fichiers PHP sur un hébergement, tu ouvres la page et un assistant d'installation te guide. Elle affiche l'état de serveurs, offre une interface d'administration et une API JSON. Elle fonctionne avec PHP 5.5 ou plus récent. Des fichiers de configuration Apache, Nginx et IIS sont fournis.

## Comment c'est branché
```mermaid
flowchart LR
    A["Navigateur"] --> B["Fichiers PHP"]
    B --> C["config.php"]
    B --> D["Interface admin"]
    B --> E["API JSON"]
```
Schéma simplifié d'après la fiche, sans diagramme fourni.

## Essayer
```bash
# déposer les fichiers sur le serveur, puis ouvrir la page dans un navigateur
# installation manuelle : remplir config.php.template, le renommer en config.php,
# puis exécuter create-server-config.php et le supprimer
```

## Coût et pièges
Gratuit. Il faut un hébergement PHP (version 5.5 ou plus, déclaré ainsi) et la mise à jour est manuelle. Le README publie des identifiants de démo.

## Ce que ce n'est pas
Pas une supervision active : c'est une page d'état. Le dépôt est archivé, donc sans correctifs, et l'auteur reconnaît un code peu propre (projet scolaire).

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : dépôt archivé en PHP, sans intérêt pour un profil data, IA ou MLOps qui a mieux pour la supervision.

