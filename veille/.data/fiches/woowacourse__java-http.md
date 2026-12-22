---
schema: 1
depot: woowacourse/java-http
source_readme_sha: 40c120497ea274d4
ecrite_le: 2026-12-22
nature: doc
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence non déclarée, matière insuffisante]
verdict: ignorer
---

# woowacourse/java-http

> **Exercice coréen d'implémentation d'un mini Tomcat** en Java, pour les apprenants d'une formation.

## Le problème
HTTP, servlets et concurrence restent théoriques tant qu'on n'a pas écrit un serveur.

## Ce que ça fait vraiment
Propose des tests d'apprentissage sur les fichiers, le cache HTTP et les threads dans study.
Fait ensuite implémenter un serveur web dans tomcat.
Les missions sont données par la plateforme de cours.

## Comment c'est branché
```mermaid
flowchart TD
  G1["settings.gradle"] --> E1["study/build.gradle"]
  G1 --> T1["tomcat/build.gradle"]
  E1 --> E3["tests File et I/O"]
  E1 --> E4["tests thread"]
  T1 --> T2["tomcat/src"]
```

## Essayer
Aucune commande documentée dans le README.

## Coût et pièges
JDK requis. Contenu en coréen, et les missions renvoient à un LMS dont l'accès n'est pas documenté.

## Ce que ce n'est pas
Ce n'est pas un serveur utilisable en production.
Ce n'est pas un cours complet en autonomie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : exercice Java en coréen, loin d'un profil data ou MLOps.

