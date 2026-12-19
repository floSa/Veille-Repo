---
schema: 1
depot: OpenFeign/feign
source_readme_sha: b819f14c382f3aba
ecrite_le: 2026-12-19
nature: bibliothèque
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: ignorer
---

# OpenFeign/feign

> Bibliothèque Java qui transforme une interface annotée en client HTTP prêt à l'emploi.

## Le problème
Écrire à la main des clients HTTP pour des API REST demande beaucoup de code répétitif, difficile à tester.

## Ce que ça fait vraiment
On déclare une interface avec `@RequestLine`, `@Param`, `@Headers`, et Feign génère l'implémentation, avec gabarits d'URL, encodeurs et décodeurs (Gson, Jackson, Moshi, JAXB), intercepteurs, métriques, journalisation. Le transport est interchangeable (Apache HttpClient, OkHttp, Java 11, Google HTTP). Limité aux API textuelles. Des options d'URI RFC 6570 sont activables par propriété système.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  IF["Interface Java annotée"] --> FB["Feign.builder()"]
  FB --> ENC["Encodeurs et décodeurs"]
  FB --> INT["Intercepteurs"]
  FB --> CL["Client : OkHttp, Apache, Java 11"]
  CL --> API["API HTTP"]
```

## Essayer
```xml
<dependency>
    <groupId>io.github.openfeign</groupId>
    <artifactId>feign-core</artifactId>
    <version>??feign.version??</version>
</dependency>
```
```java
GitHub github = Feign.builder()
                     .decoder(new GsonDecoder())
                     .target(GitHub.class, "https://api.github.com");
```

## Coût et pièges
Gratuit. Besoin réel : un JDK (Java 8 ou plus pour Feign 10 et suivants) et Maven. La version dans le XML est un champ à remplir. Les opérateurs RFC 6570 sont désactivés par défaut ; `{+x}` n'encode pas les caractères réservés.

## Ce que ce n'est pas
Pas une boîte à outils HTTP générale : il se pose sur OkHttp ou Apache. Pas pour des API binaires.

## Alternatives
- Retrofit : plus proche parent, bon choix surtout sur Android.
- OkHttp, Apache HttpClient : pour le transport brut, sous Feign.
- Jersey, CXF : clients JAX-RS avec exécution serveur.

## Pour toi
À ignorer : bibliothèque Java pour services back-end ; pour un profil data Python ou MLOps, elle n'apporte rien directement.

