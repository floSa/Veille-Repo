---
schema: 1
depot: qaiu/netdisk-fast-download
source_readme_sha: baf358227cdbc2fe
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker, service tiers]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [dépend d'un SaaS, mainteneur unique]
verdict: ignorer
---

# qaiu/netdisk-fast-download

> Service convertissant des liens de partage de disques cloud, surtout chinois, en liens directs.

## Le problème
Télécharger depuis ces services passe par des pages web peu scriptables.

## Ce que ça fait vraiment
Expose une API qui redirige vers le fichier ou renvoie le lien en JSON, dossiers compris.
Un parseur par fournisseur, avec cache, proxy et authentification par cookie ou jeton.
Backend Java Vert.x et interface Vue.

## Comment c'est branché
```mermaid
flowchart TD
  VUE["web-front"] --> WEB["web-service"]
  WEB --> PAR["parser"]
  WEB --> CORE["core"]
  CORE --> DB["core-database"]
  DOC["Dockerfile"] --> WEB
```

## Essayer
```bash
docker pull ghcr.io/qaiu/netdisk-fast-download:latest
mvn clean
mvn package -DskipTests
```

## Coût et pièges
Gratuit, avec une version professionnelle pour certains fournisseurs. Java 17 pour compiler.
La clé AES d'exemple pour le paramètre `auth` est publique : la changer, et surveiller les comptes fournis.

## Ce que ce n'est pas
Ne lève pas les limites de débit ni les droits VIP.
Les parseurs cassent quand les fournisseurs changent, et l'abus entraîne des bannissements.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : utile seulement avec des disques cloud chinois, et fragile.

