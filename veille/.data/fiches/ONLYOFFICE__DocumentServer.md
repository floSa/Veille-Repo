---
schema: 1
depot: ONLYOFFICE/DocumentServer
source_readme_sha: fcb6b052adee31be
ecrite_le: 2026-12-19
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: surveiller
---

# ONLYOFFICE/DocumentServer

> Suite bureautique collaborative auto-hébergée (texte, tableur, présentation, PDF), à intégrer dans une plateforme.

## Le problème
Éditer des documents Office à plusieurs, dans ta propre application, sans envoyer les fichiers chez un tiers.

## Ce que ça fait vraiment
Fournit des éditeurs web pour documents, tableurs, présentations, formulaires et PDF, compatibles OOXML, avec édition collaborative. Un serveur orchestre les sessions, un moteur de conversion traite les formats, et des connecteurs relient plus de 50 plateformes. La version 10.0 ajoute des outils d'IA, installés à part dans la version libre.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application hôte"] --> B["server"]
  B --> C["web-apps"]
  C --> D["sdkjs"]
  D --> B
  B --> E["core (conversion)"]
  E --> F["core-fonts / document-formats"]
```

## Essayer
```bash
sudo docker run -i -t -d -p 80:80 -e JWT_SECRET=my_jwt_secret onlyoffice/documentserver
```

## Coût et pièges
L'édition Community est gratuite (AGPL v3) mais recommandée jusqu'à 20 utilisateurs. Admin Panel, outils d'IA, cluster et mobile web sont réservés aux éditions Enterprise et Developer, payantes. Depuis la 10.0, JWT est activé par défaut.

## Ce que ce n'est pas
Pas un simple éditeur : c'est un serveur à relier à une application. Pas de gestion de fichiers ni de comptes dans la version Community.

## Alternatives
Aucune alternative nommée dans le README (Nextcloud, ownCloud, Moodle y sont cités comme plateformes intégrées).

## Pour toi
Surveiller : utile pour éditer des documents dans un outil interne sans cloud tiers, mais loin du cœur data/IA ; la licence AGPL demande attention.

