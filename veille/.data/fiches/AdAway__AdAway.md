---
schema: 1
depot: AdAway/AdAway
source_readme_sha: 14d055dd7cbf868f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# AdAway/AdAway

> **Bloqueur de publicités** pour Android, par fichier hosts ou VPN local.

## Le problème
Publicités et traqueurs s'affichent dans les applications et les navigateurs mobiles.

## Ce que ça fait vraiment
Bloque des domaines à partir de sources hosts qu'on ajoute soi-même.
Fonctionne par fichier hosts (avec root) ou par VPN local.
Met à jour les sources, sauvegarde les réglages, permet d'exclure des applications.
Modules natifs tcpdump et webserver en complément.

## Comment c'est branché
```mermaid
flowchart TD
  APP["app/src"] --> SCH["app/schemas"]
  APP --> TCP["tcpdump/jni"]
  APP --> WEB["webserver/jni"]
  APP --> SEN["sentrystub"]
  CERT["Resources/certificate"] --> WEB
```

## Essayer
Aucune commande dans le README : installer l'APK depuis adaway.org ou F-Droid.

## Coût et pièges
Gratuit, Android 8 minimum. Le mode fichier hosts demande un appareil rooté.
Rapports de bogues et télémétrie seulement sur activation volontaire.

## Ce que ce n'est pas
Pas un VPN qui chiffre ou masque ton trafic. Le blocage par domaine ne retire pas toutes les publicités.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Ignorer pour la veille métier : confort personnel sur téléphone, rien pour la data.

