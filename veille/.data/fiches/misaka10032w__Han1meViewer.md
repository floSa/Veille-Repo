---
schema: 1
depot: misaka10032w/Han1meViewer
source_readme_sha: 68ac32e7662bcce9
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [service tiers]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# misaka10032w/Han1meViewer

> **Client Android non officiel** pour consulter un site de vidéos réservé aux adultes.

## Le problème
Le site visé n'a pas de client mobile confortable avec téléchargement et listes.

## Ce que ça fait vraiment
Interface Jetpack Compose, pages analysées avec Jsoup, lecture, recherche, téléchargements en arrière-plan, historique local, verrouillage de l'application et sauvegarde.

## Comment c'est branché
```mermaid
flowchart TD
  S["écrans Compose"] --> N["NetworkRepo.kt"]
  N --> H["HanimeNetwork.kt"]
  H --> P["Parser.kt"]
  S --> D["DatabaseRepo.kt"]
  W["worker de téléchargement"] --> F["HFileManager.kt"]
```

## Essayer
```bash
git clone https://github.com/misaka10032w/Han1meViewer.git
./gradlew :app:assembleDebug
```

## Coût et pièges
Réservé aux majeurs. Il intègre Firebase (analytics et rapports de crash), et les contenus restent la propriété de leurs auteurs.
L'auteur interdit toute publicité du projet.

## Ce que ce n'est pas
Ce n'est pas un service officiel ni affilié au site.
Il casse si le site change sa structure HTML.

## Alternatives
- YenalyLiew/Han1meViewer : projet d'origine dont celui-ci est un fork.

## Pour toi
À ignorer, car c'est un client de contenu adulte sans apport data ou IA.

