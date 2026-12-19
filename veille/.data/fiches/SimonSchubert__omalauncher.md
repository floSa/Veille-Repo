---
schema: 1
depot: SimonSchubert/omalauncher
source_readme_sha: 3db0082e19506753
ecrite_le: 2026-12-19
nature: app
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# SimonSchubert/omalauncher

> Écran d'accueil Android au style Omarchy, avec un Arch Linux ARM optionnel sous proot et des agents de code.

## Le problème
Un téléphone Android ne donne pas facilement accès à un environnement Linux de bureau intégré à l'interface, ni à des agents de code depuis l'écran d'accueil.

## Ce que ça fait vraiment
Lanceur Android avec 23 thèmes Omarchy et des widgets écrits en OWL. Un Arch Linux ARM tourne sans root sous proot ; le lanceur sert de compositeur Wayland, chaque fenêtre Linux devient une tâche Android. La barre du bas envoie un prompt à Claude Code, Codex, Copilot ou opencode. La commande `omalauncher` expose position, calendrier, batterie, fichiers.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  A[app/ Kotlin Compose] --> B[Compositeur Wayland JNI]
  B --> C[proot Arch Linux ARM]
  A --> D[owl/ widgets]
  C --> E[Agents de code en terminal]
  C --> F[commande omalauncher]
  F --> A
```

## Essayer
```bash
./scripts/fetch-proot.sh
JAVA_HOME=<JDK 17> ./scripts/fetch-sherpa.sh
./gradlew :app:installFossDebug
```

## Coût et pièges
Téléphone arm64 sous Android 10 ou plus. Le système Linux pèse environ 830 Mo à télécharger. Compilation avec JDK 17 et Gradle. Licence présente mais non identifiée par GitHub : à vérifier avant réutilisation. 277 issues ouvertes.

## Ce que ce n'est pas
Pas un lanceur autonome léger : les agents de code et le Linux demandent des ressources. `omalauncher screen` exige l'accessibilité, absente de la version Google Play.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : curiosité mobile, sans lien avec un travail data ou MLOps, et licence incertaine.

