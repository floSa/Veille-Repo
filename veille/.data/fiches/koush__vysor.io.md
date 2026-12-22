---
schema: 1
depot: koush/vysor.io
source_readme_sha: ce23f27bee691e62
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence non déclarée]
verdict: ignorer
---

# koush/vysor.io

> **Site web** de Vysor, l'application qui affiche et contrôle un téléphone depuis un ordinateur.

## Le problème
Manipuler un téléphone depuis son bureau, le montrer en démonstration ou le tester à distance est peu pratique sans miroir d'écran.

## Ce que ça fait vraiment
Le dépôt contient un site statique : accueil, téléchargements par système, manuel, achat et confidentialité. Des scripts détectent le protocole local pour lancer l'application. L'application Vysor elle-même fait miroir d'écran et d'audio pour Android, et pour iOS selon les plateformes ; son code n'apparaît pas dans le schéma.

## Comment c'est branché
```mermaid
flowchart TD
  A["index.html"] --> B["download/index.html"]
  A --> C["purchase/index.html"]
  C --> D["purchase-complete/index.html"]
  B --> E["install.js"]
  B --> F["protocolcheck.js"]
  G["_redirects"] --> A
```

## Essayer
Aucune commande documentée : le README ne donne que des liens de téléchargement (Windows, Mac, Linux, navigateur, Android).

## Coût et pièges
Le site a des pages d'achat, mais le prix n'est pas documenté. Le paquet `deb` Linux ne se met pas à jour seul sans le dépôt apt, et le contrôle iOS sous Windows ou Linux demande un dongle.

## Ce que ce n'est pas
Ce n'est pas le code source de l'application : c'est sa vitrine. Sans licence déclarée, aucune réutilisation n'est autorisée par défaut.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer : un site promotionnel sans licence n'offre ni code à réutiliser ni technique utile à un profil data.

