---
schema: 1
depot: spring-projects/spring-security
source_readme_sha: 049115c5d26b6910
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: entreprise
alertes: []
verdict: ignorer
---

# spring-projects/spring-security

> Framework Java d'authentification et d'autorisation pour applications Spring, pour développeurs back-end.

## Le problème
Écrire soi-même authentification, droits d'accès et OAuth2 expose à des failles classiques.

## Ce que ça fait vraiment
Fournit l'authentification, l'autorisation par requête web ou par méthode, des permissions par objet (ACL), des clients et serveurs OAuth2, et des intégrations CAS, SAML et LDAP. Une authentification établie est stockée dans le contexte de sécurité, puis les composants d'autorisation évaluent l'accès.

## Comment c'est branché
```mermaid
flowchart TD
  A["Application"] --> B["Authentication"]
  B --> C["SecurityContext"]
  C --> D["Method security"]
  C --> E["Web security"]
  D --> F["Access decisions"]
  E --> F
```

## Essayer
```bash
git clone git@github.com:spring-projects/spring-security.git
./gradlew publishToMavenLocal
./gradlew build
```

## Coût et pièges
Gratuit. Spring Security 6 demande Spring 6 et Java 17 (JDK 17 pour compiler). Plus de 1 500 issues ouvertes. Le support commercial est payant.

## Ce que ce n'est pas
Pas une solution clés en main : c'est une bibliothèque à configurer dans une application Spring. Elle ne sert pas hors de l'écosystème Java.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : sans application Java Spring à sécuriser, elle n'a aucun usage dans un travail data, IA ou MLOps.

