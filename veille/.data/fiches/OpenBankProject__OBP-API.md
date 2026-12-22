---
schema: 1
depot: OpenBankProject/OBP-API
source_readme_sha: 6884262cbba0c531
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [beaucoup de RAM]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# OpenBankProject/OBP-API

> **API bancaire ouverte** en Scala qui uniformise l'accès aux comptes et transactions de plusieurs banques.

## Le problème
Chaque système bancaire central a ses particularités, ce qui freine les applications tierces.

## Ce que ça fait vraiment
Une API http4s avec plusieurs versions en parallèle, authentification OAuth 2, OIDC ou Direct Login, vues partageables avec floutage et annotations, limites de débit, webhooks et envoi d'e-mails.
Bases testées : PostgreSQL, MS SQL et H2.

## Comment c'est branché
```mermaid
flowchart TD
  A["pom.xml"] --> F["obp-api/pom.xml"]
  A --> E["obp-commons"]
  F --> D["obp-api/src"]
  D --> E
  H["mtls-nginx"] --> D
  G["docker"] --> D
```

## Essayer
```bash
docker pull openbankproject/obp-api
export MAVEN_OPTS="-Xmx3000m -Xss2m"
mvn -DwildcardSuites=code.api.directloginTest test
```

## Coût et pièges
Compiler demande JDK 25, Maven et jusqu'à 6 Go de mémoire. AGPL : toute modification exposée en réseau se publie.
`hostname` est obligatoire, et les e-mails sont ignorés sans `portal_external_url`.

## Ce que ce n'est pas
Ce n'est pas un connecteur prêt à l'emploi vers ta banque : il faut un adaptateur ou les données de bac à sable.
Le portail web a été retiré du dépôt.

## Alternatives
Non documenté : le README ne nomme aucun concurrent.

## Pour toi
À ignorer sauf projet fintech ou open banking, car la mise en route JVM est lourde ; le bac à sable pourrait fournir des transactions de test.

