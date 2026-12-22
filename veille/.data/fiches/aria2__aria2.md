---
schema: 1
depot: aria2/aria2
source_readme_sha: dbc1894fbff5eec1
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: adopter
---

# aria2/aria2

> **Téléchargeur en ligne de commande** multiprotocole et multisource, pour scripts et serveurs.

## Le problème
Un gros fichier téléchargé par une seule connexion est lent et reprend mal après coupure.

## Ce que ça fait vraiment
Gère HTTP(S), FTP, SFTP, BitTorrent et Metalink, en segments et depuis plusieurs sources.
Valide les morceaux avec les sommes de contrôle Metalink.
Tourne en démon pilotable par JSON-RPC ou XML-RPC.
Existe aussi en bibliothèque `libaria2`, non construite par défaut.

## Comment c'est branché
```mermaid
flowchart TD
  M["main.cc"] --> E["DownloadEngine.cc"]
  E --> G["RequestGroupMan.cc"]
  G --> H["HTTP / FTP / SFTP"]
  G --> B["BtRuntime.cc"]
  H --> T["SocketCore.cc"]
  E --> R["RpcMethod.cc"]
```

## Essayer
```bash
git clone https://github.com/aria2/aria2.git
autoreconf -i
./configure
make
```

## Coût et pièges
Gratuit. La compilation demande un compilateur C++11 et plusieurs bibliothèques. Le port forwarding BitTorrent est à configurer soi-même.

## Ce que ce n'est pas
Pas une interface graphique. Si la somme de contrôle globale échoue, il s'arrête sans retélécharger. Utiliser le RPC exposé avec prudence.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À adopter pour rapatrier de gros jeux de données ou des poids de modèles, avec reprise et vérification d'intégrité.

