---
schema: 1
depot: Johnshall/Shadowrocket-ADBlock-Rules-Forever
source_readme_sha: 80b99a91f4dd43da
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# Johnshall/Shadowrocket-ADBlock-Rules-Forever

> **Règles** Shadowrocket régénérées chaque jour, pour filtrer publicités et router le trafic sur iOS.

## Le problème
Maintenir à la main des listes de domaines bloqués, directs ou relayés est fastidieux.

## Ce que ça fait vraiment
Un script Python convertit GFWList, EasyList et d'autres sources en fichiers de règles.
Variantes : liste noire, liste blanche, partage Chine et monde, retour en Chine, publicités seules.
La publication est quotidienne, à 8 h heure de Pékin.
On charge un fichier par URL ou QR code dans l'application.

## Comment c'est branché
```mermaid
flowchart TD
  R["readme.md"] --> B["sr_top500_banlist.conf"]
  R --> W["sr_top500_whitelist.conf"]
  R --> C["sr_cnip.conf"]
  B --> BA["banlist_ad.conf"]
  R --> A["sr_ad_only.conf"]
```

## Essayer
Aucune commande documentée : dans Shadowrocket, onglet Configuration, on colle l'URL du fichier puis on télécharge.

## Coût et pièges
Règles gratuites, mais l'application Shadowrocket et un proxy sont nécessaires.
L'interception HTTPS demande de faire confiance à un certificat racine : risque à peser.

## Ce que ce n'est pas
Pas un accès VPN ni un proxy.
Le filtrage publicitaire n'est pas garanti complet, surtout en vidéo. Orienté usage depuis la Chine.

## Alternatives
- LOWERTOP/Shadowrocket : source des configurations prêtes à l'emploi.
- blackmatrix7/ios_rule_script : autre base de règles utilisée ici.

## Pour toi
Sans rapport avec la data ou l'IA et ciblé sur la Chine : aucun motif de le suivre.

