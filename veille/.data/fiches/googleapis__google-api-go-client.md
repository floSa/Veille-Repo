---
schema: 1
depot: googleapis/google-api-go-client
source_readme_sha: 861af647057cbdf3
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: autre
prerequis: [compte à créer]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: surveiller
---

# googleapis/google-api-go-client

> **Bibliothèques Go générées automatiquement** pour appeler les API Google, destinées aux développeurs Go.

## Le problème
Appeler à la main chaque API Google oblige à écrire les requêtes, les types et l'authentification.
La surface est trop large pour être maintenue manuellement.

## Ce que ça fait vraiment
Un paquet Go par API et par version, généré depuis les descriptions JSON du service Google Discovery.
L'authentification utilise par défaut les Application Default Credentials, ou un fichier de clé JSON, ou un `TokenSource`.
Le code généré partage `internal/gensupport` et les transports HTTP et gRPC.
Google le déclare complet et en mode maintenance : bogues critiques et sécurité seulement.

## Comment c'est branché
```mermaid
flowchart TD
  LIST["api-list.json"] --> GEN["google-api-go-generator"]
  GEN --> CMP["compute/v1 - compute-gen.go"]
  GEN --> GKE["gkehub/v1 - gkehub-gen.go"]
  CMP --> GS["internal/gensupport"]
  GS --> TR["transport/http et transport/grpc"]
  CRED["internal/creds.go"] --> TR
```

## Essayer
```bash
go get google.golang.org/api/tasks/v1
```

## Coût et pièges
Il faut un projet Google et des identifiants ; les quotas et la facturation dépendent de chaque API.
Le générateur est considéré en bêta : des changements cassants peuvent arriver d'une version à l'autre. `WithCredentialsFile` est déprécié pour risque de sécurité.

## Ce que ce n'est pas
Ce n'est pas la bibliothèque recommandée pour Google Cloud (Datastore, Pub/Sub) : le README renvoie aux Cloud Client Libraries for Go.
Aucune nouvelle fonctionnalité n'est prévue.

## Alternatives
- Cloud Client Libraries for Go : plus idiomatiques pour les services Google Cloud.

## Pour toi
À surveiller : utile seulement si un outil MLOps en Go doit appeler une API Google hors Cloud (Sheets, Tasks), sinon les Cloud Client Libraries sont indiquées.

