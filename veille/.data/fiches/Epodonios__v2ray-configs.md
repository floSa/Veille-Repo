---
schema: 1
depot: Epodonios/v2ray-configs
source_readme_sha: 70ad8666adc43a7a
ecrite_le: 2026-12-22
nature: dataset
deploiement: rien à installer
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# Epodonios/v2ray-configs

> **Listes de configurations de proxys V2Ray gratuites, mises à jour automatiquement.**

## Le problème
Trouver un serveur proxy fonctionnel dans un réseau filtré prend du temps.

## Ce que ça fait vraiment
Le dépôt publie des liens d'abonnement, globaux, en Base64 ou par protocole (VMess, VLess, Trojan, Shadowsocks).
Des paquets de 250 configurations sont proposés.
Le README vante aussi MEMENTO, un gestionnaire de configurations Windows, et un script de test de latence.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart TD
  MAJ["Mise à jour automatique"] --> ALL["All_Configs_Sub.txt"]
  MAJ --> SPLIT["Splitted-By-Protocol"]
  ALL --> CLIENT["Client V2Ray"]
  SPLIT --> CLIENT
  CLIENT --> SRV["Serveurs tiers"]
```

## Essayer
Aucune commande documentée : coller un lien d'abonnement dans un client comme v2rayNG.

## Coût et pièges
Gratuit, mais les serveurs sont d'origine inconnue et peuvent observer le trafic.
L'usage peut être restreint par la loi ou la politique de l'entreprise.

## Ce que ce n'est pas
Pas un VPN de confiance ni un service avec garantie d'anonymat, malgré les promesses du README.

## Alternatives
Aucun dépôt alternatif nommé ; v2rayNG, Hiddify Next et v2rayN sont des clients.

## Pour toi
À ignorer et surtout à ne pas brancher sur un poste professionnel, à cause de serveurs non vérifiables.

