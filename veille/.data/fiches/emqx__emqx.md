---
schema: 1
depot: emqx/emqx
source_readme_sha: e187f6d127f568de
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: freemium
maturite: éprouvé
gouvernance: entreprise
alertes: [licence à clauses commerciales, licence à vérifier]
verdict: surveiller
---

# emqx/emqx

> **Broker MQTT en cluster** pour connecter des objets et router leurs messages vers d'autres systèmes.

## Le problème
Ingérer les messages de très nombreux capteurs et les distribuer aux bases et files est complexe.

## Ce que ça fait vraiment
Accepte MQTT et d'autres protocoles (CoAP, MQTT-SN, LwM2M, QUIC), authentifie et route les publications.
Un moteur de règles en SQL transforme et exporte vers Kafka, PostgreSQL, ClickHouse et d'autres.
Files durables, registre de schémas, tableau de bord, Prometheus et OpenTelemetry.

## Comment c'est branché
```mermaid
flowchart TD
  LS["emqx_listeners.erl"] --> CH["emqx_channel.erl"]
  CH --> BR["emqx_broker.erl"]
  BR --> RT["emqx_router.erl"]
  BR --> RE["emqx_rule_runtime.erl"]
  RE --> BG["emqx_bridge_v2.erl"]
  RT --> DS["emqx_ds.erl"]
  GW["emqx_gateway.erl"] --> BR
```

## Essayer
```bash
docker run -d --name emqx -p 1883:1883 -p 8083:8083 -p 8084:8084 -p 8883:8883 -p 18083:18083 emqx/emqx-enterprise:latest
```

## Coût et pièges
Licence BSL 1.1 depuis la 5.9 : lire les conditions avant la production. Compiler exige le fork Erlang/OTP d'EMQX.

## Ce que ce n'est pas
Plus une édition open source au sens habituel.
Pas un remplacement de Kafka pour l'historique long.

## Alternatives
Aucun dépôt alternatif nommé dans le README.

## Pour toi
À surveiller si tu alimentes des modèles avec des données de capteurs, car les passerelles sont utiles, mais la BSL impose une vérification.

