---
schema: 1
depot: infosave2007/aivpn
source_readme_sha: fad629f7beb64df0
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# infosave2007/aivpn

> **VPN expérimental en Rust** dont le trafic UDP imite d'autres protocoles, pour la recherche réseau.

## Le problème
Un tunnel VPN classique se reconnaît à sa forme de trafic.

## Ce que ça fait vraiment
Il chiffre un tunnel UDP avec confidentialité persistante et façonne tailles et intervalles selon des profils.
Un petit réseau de neurones surveille les statistiques et change de profil.
Serveur Linux, clients bureau et mobiles, panneau web d'administration.

## Comment c'est branché
```mermaid
flowchart TD
  common["aivpn-common"] --> server["aivpn-server"]
  common --> client["aivpn-client"]
  client --> win["aivpn-windows"]
  client --> android["platforms/android"]
  web["platforms/aivpn-web"] --> server
  deploy["deploy"] --> server
```

## Essayer
```bash
mkdir -p config
docker compose up -d aivpn-server
sudo ufw allow 443/udp
sudo ./aivpn-client -k "aivpn://..."
```

## Coût et pièges
Un VPS à ta charge. Le serveur modifie le routage et le NAT de la machine.
La version 1.2.0 impose de mettre à jour serveurs et clients ensemble.

## Ce que ce n'est pas
L'auteur ne garantit ni anonymat ni contournement du blocage.
Un nom de profil ne prouve pas que le trafic est indiscernable.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À ignorer, car c'est un projet de recherche réseau sans garantie et hors du champ data.

