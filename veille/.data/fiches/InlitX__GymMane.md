---
schema: 1
depot: InlitX/GymMane
source_readme_sha: 19708504b1618998
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# InlitX/GymMane

> **Carnet de musculation Android** hors ligne, sans compte ni publicité, pour les pratiquants.

## Le problème
Les applications de suivi sportif demandent souvent un compte et envoient les données ailleurs. On veut noter ses séries sans cela.

## Ce que ça fait vraiment
On touche les muscles sur une carte du corps pour obtenir une séance, puis on saisit séries, charges et repos. Courbes de force, records, mesures et photos. Plus de 500 exercices animés. Export CSV et sauvegarde ZIP, import depuis Hevy, Strong et d'autres. Un module nutrition est en bêta.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["lib/main.dart"] --> SCR["lib/screens"]
  SCR --> WID["lib/widgets"]
  SCR --> STA["lib/state"]
  STA --> SVC["lib/services"]
  SVC --> PKG["packages/sync"]
  PKG --> SRV["server/lib"]
```

## Essayer
Aucune commande documentée : installation depuis F-Droid, IzzyOnDroid, OpenAPK, Obtainium ou les releases GitHub (APK `arm64-v8a` par défaut).

## Coût et pièges
Gratuit. Android 7.0 minimum. La licence GPL-3.0 impose ses conditions à toute redistribution modifiée.

## Ce que ce n'est pas
Pas encore disponible sur iOS, Wear OS ou ordinateur. L'application n'a pas la permission internet : pas de synchronisation dans cette version, bien que le code contienne un serveur de synchronisation optionnel. La nutrition n'a ni scanner ni base en ligne.

## Alternatives
- openGym : source d'import citée dans le README.
- Hevy et Strong : applications citées comme sources d'import.

## Pour toi
Ignorer pour le métier : application personnelle sans apport data ou MLOps, à part un export CSV exploitable si vous vous entraînez.

