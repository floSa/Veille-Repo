---
schema: 1
depot: cloudwego/hertz
source_readme_sha: f0e2c1e10ec3e51e
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# cloudwego/hertz

> **Un framework HTTP en Go** pour construire des microservices, issu de ByteDance.

## Le problème
Les microservices Go à fort trafic butent sur les performances et la personnalisation des frameworks courants.
Adapter protocole ou couche réseau y est difficile.

## Ce que ça fait vraiment
`hertz.go` crée le moteur de `pkg/route`, qui route par arbre et confie les requêtes au serveur HTTP/1.
La couche réseau est interchangeable entre Netpoll (par défaut) et la bibliothèque standard.
L'outil `hz` génère le code du projet ; des extensions couvrent authentification, métriques, découverte de services, WebSocket et HTTP2.

## Comment c'est branché
```mermaid
flowchart TD
  hz["pkg/app/server/hertz.go"] --> eng["pkg/route/engine.go"]
  eng --> tree["pkg/route/tree.go"]
  eng --> h1["pkg/protocol/http1/server.go"]
  eng --> np["pkg/network/netpoll/transport.go"]
  eng --> std["pkg/network/standard/transport.go"]
  cli["cmd/hz/main.go"] --> gen["cmd/hz/generator/router.go"]
```

## Essayer
Aucune commande dans le README ; le code d'exemple est dans le dépôt Hertz-Examples.

## Coût et pièges
Gratuit ; demande Go. Les chiffres de performance sont relatifs, comme le README le reconnaît lui-même.
Plusieurs fonctions dépendent d'extensions communautaires séparées (`hertz-contrib`).

## Ce que ce n'est pas
Ce n'est pas une passerelle d'API ni un serveur d'inférence.
L'ouverture ne couvre que les capacités jugées stables.

## Alternatives
Le README cite gin, echo et fasthttp comme inspirations ; il ne les présente pas comme alternatives détaillées.

## Pour toi
À ignorer si ton service IA est en Python : l'intérêt n'existe que pour des microservices Go.

