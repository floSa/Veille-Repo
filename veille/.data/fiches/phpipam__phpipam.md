---
schema: 1
depot: phpipam/phpipam
source_readme_sha: a71cf89bb62a627a
ecrite_le: 2026-12-22
nature: app
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# phpipam/phpipam

> **Application web de gestion d'adresses IP pour administrateurs réseau.**

## Le problème
Suivre sous-réseaux et adresses dans un tableur mène aux conflits.
Il manque une source commune.

## Ce que ça fait vraiment
Interface web et API REST en PHP au-dessus d'une base MySQL.
Une intégration annuaire LDAP est présente.
Une démonstration en ligne est disponible.

## Comment c'est branché
```mermaid
flowchart TD
  ix["index.php"] --> pages["public/app"]
  api["public/api"] --> fapi["functions/api"]
  pages --> cls["functions/classes"]
  fapi --> cls
  cls --> db["db/SCHEMA.sql"]
  cls --> ldap["functions/adLDAP"]
```

## Essayer
```bash
php functions/scripts/reset-admin-password.php
```
Cette commande ne sert qu'à réinitialiser le mot de passe ; l'installation est documentée ailleurs.

## Coût et pièges
PHP et MySQL requis ; changer l'accès par défaut `Admin / ipamadmin`.
Images Docker maintenues par la communauté ; 1 844 issues ouvertes ; licence non détectée.

## Ce que ce n'est pas
Ce n'est pas un serveur DHCP ou DNS.
Derrière un proxy inverse, les en-têtes X_FORWARDED doivent être filtrés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : outil d'administration réseau, sans rôle pour un profil data / IA.

