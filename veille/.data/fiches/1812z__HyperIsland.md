---
schema: 1
depot: 1812z/HyperIsland
source_readme_sha: 9779ce11f647b245
ecrite_le: 2026-12-22
nature: extension
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, matière insuffisante]
verdict: ignorer
---

# 1812z/HyperIsland

> **Module LSPosed** qui transforme les notifications HyperOS en îlot dynamique, pour utilisateurs Android.

## Le problème
Les notifications et les toasts de HyperOS dispersent l'attention.
Le gestionnaire de téléchargement n'offre pas cette présentation.

## Ce que ça fait vraiment
Il affiche téléchargements et notifications en îlot, avec pause, reprise et annulation.
Il ajoute des effets de verre, un îlot persistant et l'interception des toasts.
Un résumé optionnel passe par un modèle compatible OpenAI.

## Comment c'est branché
```mermaid
flowchart TD
  APP["MainActivity.kt"] --> SET["SettingsPage.kt"]
  SET --> PREF["Préférences"]
  PREF --> CFG["ConfigManager.kt"]
  MOD["HyperIslandModule.kt"] --> UI["Hooks SystemUI"]
  UI --> DATA["IslandDataManager.kt"]
  APP --> AI["AiConfigService.kt"]
```

## Essayer
```bash
./android/gradlew -p android :app:assembleRelease
```

## Coût et pièges
Téléphone HyperOS 3 ou 4 avec LSPosed, donc appareil modifié ; JDK 21 pour compiler.
Le résumé IA envoie le contenu des notifications au fournisseur choisi.

## Ce que ce n'est pas
Ce n'est pas une application autonome sans LSPosed.
Ce n'est pas un module pour les autres surcouches Android.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : personnalisation de téléphone, sans valeur professionnelle.

