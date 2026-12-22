---
schema: 1
depot: fullstorydev/grpcurl
source_readme_sha: e296d0eb646439dc
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: adopter
---

# fullstorydev/grpcurl

> **Un curl pour serveurs gRPC**, qui envoie du JSON depuis la ligne de commande ou les scripts.

## Le problème
gRPC encode en protobuf binaire sur HTTP/2 : `curl` ne permet pas de tester un service.
Il faudrait écrire un client pour chaque essai.

## Ce que ça fait vraiment
Il invoque les méthodes, y compris en streaming bidirectionnel, à partir de messages JSON.
Il liste et décrit services et types par réflexion serveur, fichiers `.proto` ou protoset.
TLS, TLS mutuel et texte clair sont pris en charge ; `-H` ajoute des métadonnées.
Le dépôt expose aussi un paquet Go pour bâtir d'autres outils d'invocation dynamique.

## Comment c'est branché
```mermaid
flowchart TD
  CM["cmd/grpcurl/grpcurl.go"] --> GC["grpcurl.go"]
  GC --> DS["desc_source.go"]
  GC --> IV["invoke.go"]
  DS --> IV
  IV --> FM["format.go"]
  TS["internal/testing/test_server.go"] --> GC
```

## Essayer
```bash
brew install grpcurl
go install github.com/fullstorydev/grpcurl/cmd/grpcurl@latest
grpcurl -plaintext grpc.server.com:80 my.custom.server.Service/Method
grpcurl localhost:8787 list my.custom.server.Service
```

## Coût et pièges
Gratuit, binaire ou image Docker. Sans réflexion sur le serveur, il faut fournir les `.proto` ou protoset.
Sous Docker, `localhost` demande `host.docker.internal` ou le réseau hôte, et `-d @` exige `-i`.

## Ce que ce n'est pas
Pas un outil de charge ni une interface graphique.
Les arguments doivent précéder l'adresse et le nom de la méthode.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À adopter pour déboguer des serveurs de modèles ou services exposés en gRPC, sans écrire de client jetable.

