---
schema: 1
depot: gaul/s3proxy
source_readme_sha: e983b59235908896
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: []
verdict: adopter
---

# gaul/s3proxy

> Proxy exposant l'API S3 devant Azure, GCS, Swift, SFTP ou le disque local.

## Le problème
Un code écrit pour S3 ne parle pas aux autres stockages objets.
Tester sans compte Amazon demande un substitut local.

## Ce que ça fait vraiment
Reçoit des requêtes S3 et les traduit vers le backend configuré par un fichier de propriétés.
Permet d'affecter des buckets à des backends distincts et d'ajouter des middlewares (lecture seule, latence, alias).
S'embarque aussi dans une application Java.
De nombreuses fonctions S3 manquent : politiques de bucket, lifecycle, notifications, object lock, tagging.

## Comment c'est branché
```mermaid
flowchart TD
  pom["pom.xml"] --> mn["src/main"]
  dk["Dockerfile"] --> pom
  k8["examples/kubernetes"] --> dk
  ts["src/test"] --> mn
  s3["s3-tests"] --> mn
  enc["docs/Encryption.md"] --> mn
```

## Essayer
```bash
mkdir /tmp/s3proxy
chmod +x s3proxy
s3proxy --properties s3proxy.conf
curl --request PUT http://localhost:8080/testbucket
curl http://localhost:8080/
```

## Coût et pièges
Java 17 ou plus hors Docker. Les limites varient selon le backend (ETag, versioning, chiffrement) : vérifier le tableau du README.
L'exemple d'accès anonyme (`s3proxy.authorization=none`) ne doit pas être exposé.

## Ce que ce n'est pas
Pas un serveur de stockage complet : la compatibilité S3 est large mais partielle.
Le backend `filesystem` ne fait ni versioning ni chiffrement côté serveur.

## Alternatives
- minio : fonctions voisines quand on veut du stockage local.
- s3mock : mock S3 d'Adobe pour les tests.
- Zenko : approche multi-cloud comparable.

## Pour toi
À adopter pour tester des pipelines de données S3 en local ou porter du code S3 vers Azure ou GCS, sans compte Amazon.

