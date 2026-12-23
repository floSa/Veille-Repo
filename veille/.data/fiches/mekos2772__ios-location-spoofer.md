---
schema: 1
depot: mekos2772/ios-location-spoofer
source_readme_sha: 9c6bc7fed998e85c
ecrite_le: 2026-12-23
nature: outil
deploiement: autre
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# mekos2772/ios-location-spoofer

> **Modules de proxy** qui réécrivent la réponse de localisation Apple pour changer la position d'un iPhone.

## Le problème
Changer la position que calcule un iPhone demande d'ordinaire un ordinateur, un jailbreak ou un compte développeur. Ce dépôt passe par le déchiffrement HTTPS d'une application de proxy installée sur le téléphone.

## Ce que ça fait vraiment
Un script intercepte la réponse `/clls/wloc` et remplace les coordonnées des points Wi-Fi et des antennes cellulaires, sans toucher aux autres champs.
Des modules sont fournis pour Shadowrocket, Surge, Loon, Quantumult X et Stash.
Un sélecteur de carte optionnel (Node avec SQLite, ou Cloudflare Worker) sert les coordonnées, avec jetons et console d'administration.
Le GPS matériel n'est pas modifié.

## Comment c'est branché
```mermaid
flowchart TD
  M["ios-location-spoofer.sgmodule"] --> P["Application de proxy"]
  A["Service de localisation Apple"] --> P
  P --> S["location-spoofer.js"]
  S --> I["iPhone"]
  UI["location-picker/server.js"] --> DB[("db.js")]
  UI --> C["Configuration distante"]
  C --> S
```

## Essayer
```bash
TOKEN=$(openssl rand -hex 24) PORT=8080 node server.js
```
```bash
cd location-picker
{ echo "TOKEN=$(openssl rand -hex 24)"; echo "ADMIN_TOKEN=$(openssl rand -hex 24)"; } > .env
docker compose up -d
```
Les modules eux-mêmes s'importent depuis l'application de proxy, sans commande.

## Coût et pièges
Il faut installer et approuver un certificat racine sur le téléphone : le proxy peut alors déchiffrer le trafic des domaines listés.
Depuis iOS 26, le cache de localisation impose un redémarrage. Le sélecteur de carte en Node exige Node 24 ou plus.

## Ce que ce n'est pas
Pas une simulation GPS : avec un bon signal satellite, iOS peut ignorer la position réseau.
La documentation est en chinois, et l'usage peut enfreindre les conditions des applications qui vérifient la position.

## Alternatives
- acheong08/ios-location-spoofer : la recherche d'origine dont ce dépôt dérive, à préférer pour comprendre le protocole.

## Pour toi
À ignorer : sans rapport avec la data ou le MLOps, et la mise en place exige un certificat de déchiffrement sur ton téléphone.

