---
schema: 1
depot: ls1intum/Artemis
source_readme_sha: 4a5511d3991ead61
ecrite_le: 2026-12-22
nature: service
deploiement: docker
prerequis: [Docker]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: []
verdict: surveiller
---

# ls1intum/Artemis

> **Plateforme universitaire auto-hébergée d'exercices interactifs avec évaluation et retour individuel.**

## Le problème
Corriger des centaines de rendus de programmation ou de modélisation avec un retour individuel ne passe pas à l'échelle à la main.

## Ce que ça fait vraiment
Compile, teste et analyse les rendus de code avec son propre dépôt Git (LocalVC) et sa propre intégration continue (LocalCI).
Gère quiz, texte, modélisation, fichiers, examens en ligne, détection de plagiat et parcours par compétences.
Des services d'IA facultatifs (Iris, Athena, Hyperion) assistent sans remplacer le jugement de l'enseignant.

## Comment c'est branché
```mermaid
flowchart TD
  GR["build.gradle"] --> MAIN["src/main - serveur et client"]
  ANG["angular.json"] --> MAIN
  TEST["src/test"] --> MAIN
  MAIN --> DOCK["deployment/docker"]
  MAIN --> HELM["deployment/helm"]
  DOCS["documentation/docs"] --> MAIN
```

## Essayer
```bash
export ARTEMIS_DOCKER_GROUP_ID=$(getent group docker | cut -d: -f3)
docker compose --env-file .env -f deployment/docker/artemis-dev-local-vc-local-ci-postgres.yml pull
docker compose --env-file .env -f deployment/docker/artemis-dev-local-vc-local-ci-postgres.yml up
```

## Coût et pièges
Logiciel gratuit, mais à héberger : PostgreSQL et agents de compilation. L'instance d'essai a un compte administrateur par défaut à ne pas exposer. Jenkins et MySQL disparaissent avec Artemis 11.

## Ce que ce n'est pas
Ce n'est pas un service hébergé clés en main, hors offre ponctuelle de l'équipe TUM. Les fonctions d'IA sont externes et à configurer, certaines avec leurs propres services.

## Alternatives
Aucune alternative nommée dans le README, qui renvoie à une comparaison en ligne.

## Pour toi
À surveiller si tu enseignes la data ou le ML avec des rendus de code notés automatiquement, sinon c'est trop lourd pour un usage personnel.

