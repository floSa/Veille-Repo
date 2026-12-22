---
schema: 1
depot: h2y/Shadowrocket-ADBlock-Rules
source_readme_sha: 01f7e060e101f3a0
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence à vérifier, archivé, dernier commit ancien]
verdict: ignorer
---

# h2y/Shadowrocket-ADBlock-Rules

> **Fichiers de règles** Shadowrocket sur iOS : filtrage publicitaire et choix entre proxy et direct.

## Le problème
Sur iOS, choisir à la main quels domaines passent par un proxy et bloquer les publicités est fastidieux.
Sans listes à jour, des sites restent inaccessibles ou des publicités passent.

## Ce que ça fait vraiment
Des scripts Python convertissent GFWList, les listes EasyList et le top 500 des sites en fichiers `.conf`.
Des listes manuelles et des modèles sont fusionnés par `build_confs.py`.
Plusieurs variantes : liste noire, liste blanche, découpage national, avec ou sans publicité.
L'auteur annonce l'arrêt des mises à jour.

## Comment c'est branché
```mermaid
flowchart TD
  auto["factory/auto_build.sh"] --> gf["factory/gfwlist.py"]
  auto --> ad["factory/ad.py"]
  gf --> res["factory/resultant/gfw.list"]
  ad --> res
  res --> bc["factory/build_confs.py"]
  mp["factory/manual_proxy.txt"] --> bc
  bc --> conf["sr_top500_banlist_ad.conf"]
```

## Essayer
Aucune commande documentée. Le README demande de scanner le QR code d'une règle depuis la page « Configuration » de Shadowrocket.

## Coût et pièges
Les fichiers ne fournissent aucun accès proxy : il faut Shadowrocket et un fournisseur de nœuds à part.
Le README met en avant un fournisseur avec lien d'invitation.

## Ce que ce n'est pas
Pas un outil de contournement autonome, seulement du texte de règles.
Les listes sont figées : le filtrage publicitaire se dégrade avec le temps.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : projet archivé depuis des années et sans lien avec la data ou l'IA.

