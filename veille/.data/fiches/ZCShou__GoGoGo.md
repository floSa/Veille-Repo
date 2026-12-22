---
schema: 1
depot: ZCShou/GoGoGo
source_readme_sha: 05461aa8604147fb
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: freemium
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# ZCShou/GoGoGo

> **Simulateur de position GPS** pour Android, avec itinéraires et joystick, pour tests de localisation.

## Le problème
Tester une application géolocalisée sans se déplacer demande de fournir de fausses positions.

## Ce que ça fait vraiment
Choisit un point ou un itinéraire sur carte et le simule via l'interface Android de position fictive.
Joystick flottant, vitesses réglables, favoris et import ou export GPX.
S'appuie sur le SDK de carte Baidu ; aucun root en général.

## Comment c'est branché
```mermaid
flowchart TD
  UI["app/src activités"] --> SVC["Service de position"]
  UI --> MAP["SDK Baidu app/libs"]
  GPX["Fichiers GPX"] --> UI
  SVC --> SYS["Position fictive Android"]
  BG["app/build.gradle"] --> UI
  KS["keystore/GoGoGo.jks"] --> BG
```

## Essayer
Aucune commande documentée : installer l'APK des Releases puis la désigner comme application de position fictive.

## Coût et pièges
Android 10+ en ARM64. Certaines fonctions demandent un compte et une adhésion.
Tromper des services qui se fient à la position peut violer leurs conditions.

## Ce que ce n'est pas
Pas une garantie que les autres applications acceptent la position simulée.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer, car c'est un outil de test mobile avec fonctions payantes, hors du champ data.

