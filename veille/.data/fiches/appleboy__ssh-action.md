---
schema: 1
depot: appleboy/ssh-action
source_readme_sha: 580b8ba608a96c96
ecrite_le: 2026-12-22
nature: extension
deploiement: rien à installer
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# appleboy/ssh-action

> **Action GitHub** qui exécute des commandes sur un serveur distant par SSH.

## Le problème
Déployer depuis la CI vers une machine à soi oblige à gérer clés, connexion et script à la main.

## Ce que ça fait vraiment
Exécute un script ou un fichier sur un ou plusieurs hôtes, avec clé ou mot de passe, passage de variables, rebond par proxy, vérification d'empreinte et capture de la sortie. Repose sur Go et drone-ssh.

## Comment c'est branché
```mermaid
flowchart TD
  W["Workflow GitHub Actions"] --> A["action.yml"]
  A --> B["entrypoint.sh"]
  G[".goreleaser.yaml"] --> B
  B --> P["Proxy facultatif"]
  P --> H["Hôte SSH"]
```

## Essayer
```yaml
uses: appleboy/ssh-action@v1
with:
  host: ${{ secrets.HOST }}
  username: ${{ secrets.USERNAME }}
  key: ${{ secrets.KEY }}
  script: whoami
```

## Coût et pièges
Action gratuite, minutes GitHub selon ton offre, serveur à fournir. Renseigner `fingerprint` contre l'interception. Sans `set -e`, une erreur n'arrête pas le script. Sans `version`, la dernière version de drone-ssh est prise.

## Ce que ce n'est pas
Ce n'est pas un outil de déploiement avec retour arrière ni de gestion de configuration.

## Alternatives
Aucune nommée comme remplaçante.

## Pour toi
Pratique pour déployer un modèle ou un service sur un serveur GPU loué ; épingle la version et la clé d'hôte.

