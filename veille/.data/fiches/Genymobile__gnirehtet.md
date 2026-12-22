---
schema: 1
depot: Genymobile/gnirehtet
source_readme_sha: 4d3c319a430dc516
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: entreprise
alertes: [dernier commit ancien]
verdict: ignorer
---

# Genymobile/gnirehtet

> **Partage de la connexion Internet d'un ordinateur vers un Android par adb, sans root.**

## Le problème
Un appareil Android sans réseau utilisable ne peut pas profiter de la connexion de l'ordinateur auquel il est branché, du moins sans droits root.

## Ce que ça fait vraiment
Un service VPN sur l'appareil envoie les paquets IP à un relais sur l'ordinateur, via un tunnel adb.
Le relais, en Rust ou en Java, les route vers de vraies connexions TCP et UDP sur IPv4.
Pas d'interface : tout se pilote en ligne de commande, avec un mode `autorun` pour tous les appareils.

## Comment c'est branché
```mermaid
flowchart TD
  act["GnirehtetActivity.java"] --> svc["GnirehtetService.java"]
  svc --> fwd["Forwarder.java"]
  fwd --> tun["PersistentRelayTunnel.java"]
  tun --> rsrv["tunnel_server.rs"]
  rsrv --> rrout["router.rs"]
  rrout --> rtcp["tcp_connection.rs"]
  rrout --> rudp["udp_connection.rs"]
```

## Essayer
```bash
brew install gnirehtet
./gnirehtet run
./gnirehtet autorun
```

## Coût et pièges
Gratuit. Il faut adb, le débogage USB activé et Android 5.0 au minimum ; la version Java exige Java 8.
L'archive macOS est une ancienne version.

## Ce que ce n'est pas
Pas un projet suivi : le README dit qu'il n'est plus maintenu activement, hors blocages majeurs.
Pas d'IPv6.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour la data ou le MLOps : c'est un utilitaire de connectivité Android, utile seulement si tu testes une appli sur un appareil sans réseau.

