---
schema: 1
depot: dart-lang/http
source_readme_sha: a519cc11fd137a68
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

# dart-lang/http

> Monodépôt Dart de clients HTTP et WebSocket pour mobile, bureau et navigateur.

## Le problème
Chaque plateforme a sa pile réseau. Sans API commune, le code Dart doit se réécrire selon la cible.

## Ce que ça fait vraiment
Le paquet `http` expose une API composable à base de Future, identique sur toutes les plateformes. `cupertino_http`, `cronet_http` et `ok_http` branchent les clients natifs derrière cette API. D'autres paquets couvrent HTTP/2, les WebSockets, et des tests de conformité vérifient les implémentations.

## Comment c'est branché
```mermaid
flowchart TD
  HTTP["pkgs/http"] --> CUP["pkgs/cupertino_http"]
  HTTP --> CRON["cronet_http et ok_http"]
  HTTP --> H2["pkgs/http2"]
  CONF["http_client_conformance_tests"] --> HTTP
  EX["pkgs/flutter_http_example"] --> HTTP
  MONO["mono_repo.yaml"] --> CI["tool/ci.sh"]
```

## Essayer
Aucune commande documentée dans ce README.

## Coût et pièges
Gratuit, BSD-3-Clause. Il faut Dart ou Flutter ; les implémentations natives sont des plugins Flutter séparés à ajouter soi-même.

## Ce que ce n'est pas
Ce n'est pas un serveur web ni un client d'API métier avec authentification intégrée. Le README est un index de paquets, pas un tutoriel.

## Alternatives
Aucune extérieure nommée dans le README.

## Pour toi
À ignorer en data et MLOps : bibliothèque de base pour applications Dart, sans intérêt hors Flutter.

