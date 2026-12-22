---
schema: 1
depot: bootdotdev/bootdev
source_readme_sha: 6baa223c9c990615
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [dépend d'un SaaS]
verdict: ignorer
---

# bootdotdev/bootdev

> **Outil en ligne de commande pour valider les leçons Boot.dev depuis son terminal.**

## Le problème
Les exercices pratiques d'une plateforme de cours tournent en local.
Il faut un moyen de les vérifier et de les rendre.

## Ce que ça fait vraiment
La commande se connecte au compte Boot.dev et récupère la leçon.
Elle exécute des vérifications de commandes et de requêtes HTTP, puis envoie le résultat à l'API.
La configuration permet de changer l'URL de base des tests et les couleurs.

## Comment c'est branché
```mermaid
flowchart TD
  main["main.go"] --> root["cmd/root.go"]
  root --> login["cmd/login.go"]
  root --> run["cmd/run.go"]
  run --> cl["client/lessons.go"]
  run --> runner["checks/runner.go"]
  runner --> rd["render/render.go"]
```

## Essayer
```bash
go install github.com/bootdotdev/bootdev@latest
bootdev login
bootdev run
bootdev submit
```

## Coût et pièges
Il faut une toolchain Go et un compte Boot.dev ; le tarif des cours n'est pas documenté dans le README.
L'outil impose la mise à jour avant de se connecter ou de soumettre.

## Ce que ce n'est pas
Ce n'est pas un exécuteur de tests générique : il ne sert qu'aux leçons Boot.dev.
Il n'apporte aucun contenu de cours.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf si tu suis les cours Boot.dev : l'outil n'a aucun usage hors de leur plateforme.

