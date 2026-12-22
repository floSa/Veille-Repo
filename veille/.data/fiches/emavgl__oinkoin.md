---
schema: 1
depot: emavgl/oinkoin
source_readme_sha: e170f5dc66cf9b51
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: éprouvé
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# emavgl/oinkoin

> **Suivi de dépenses** hors ligne et sans publicité pour Android, Linux et Windows.

## Le problème
Les applications de budget envoient souvent les données financières en ligne ou affichent des publicités.

## Ce que ça fait vraiment
Saisie rapide des dépenses, statistiques et graphiques, sans permission spéciale ni réseau.
La version PRO ajoute sauvegarde, récurrences, étiquettes et plages de dates ; elle est gratuite via F-Droid.

## Comment c'est branché
```mermaid
flowchart TD
  main["lib/main.dart"] --> rec["lib/records"]
  main --> stat["lib/statistics"]
  main --> set["lib/settings"]
  rec --> serv["lib/services"]
  serv --> mod["lib/models"]
  scr["scripts/"] --> andr["android/app"]
```

## Essayer
Aucune commande documentée : installer depuis le Play Store, F-Droid ou les releases GitHub.

## Coût et pièges
Base gratuite, PRO payante hors F-Droid. F-Droid peut tarder à publier la dernière version.

## Ce que ce n'est pas
Sans lien avec une cryptomonnaie, malgré les arnaques signalées.
Pas de synchronisation en ligne.

## Alternatives
- Aucune citée dans le README.

## Pour toi
Ignorer : application personnelle de budget, utile au quotidien mais sans apport technique pour la data ou l'IA.

