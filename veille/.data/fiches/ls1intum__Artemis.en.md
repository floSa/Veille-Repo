# ls1intum/Artemis

> **Self-hosted university platform for interactive exercises with individual assessment and feedback.**

## The problem
Grading hundreds of programming or modelling submissions with individual feedback does not scale by hand.

## What it actually does
Compiles, tests and analyses code submissions with its own Git repository (LocalVC) and its own continuous integration (LocalCI).
Handles quizzes, text, modelling, files, online exams, plagiarism detection and competency paths.
Optional AI services (Iris, Athena, Hyperion) assist without replacing the instructor's judgement.

## How it is wired
```mermaid
flowchart TD
  GR["build.gradle"] --> MAIN["src/main - serveur et client"]
  ANG["angular.json"] --> MAIN
  TEST["src/test"] --> MAIN
  MAIN --> DOCK["deployment/docker"]
  MAIN --> HELM["deployment/helm"]
  DOCS["documentation/docs"] --> MAIN
```

## Trying it
```bash
export ARTEMIS_DOCKER_GROUP_ID=$(getent group docker | cut -d: -f3)
docker compose --env-file .env -f deployment/docker/artemis-dev-local-vc-local-ci-postgres.yml pull
docker compose --env-file .env -f deployment/docker/artemis-dev-local-vc-local-ci-postgres.yml up
```

## Cost and gotchas
Free software, but you have to host it: PostgreSQL and build agents. The trial instance has a default administrator account that must not be exposed. Jenkins and MySQL disappear with Artemis 11.

## What it is not
It is not a turnkey hosted service, apart from a one-off offer from the TUM team. The AI features are external and need configuring, some with their own services.

## Alternatives
No alternative named in the README, which points to an online comparison.

## For you
Worth watching if you teach data or ML with automatically graded code submissions, otherwise it is too heavy for personal use.
