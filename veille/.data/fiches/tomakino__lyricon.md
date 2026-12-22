---
schema: 1
depot: tomakino/lyricon
source_readme_sha: 54faa0b310be0a7f
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# tomakino/lyricon

> **Module Xposed qui affiche les paroles de musique dans la barre d'état Android.**

## Le problème
Suivre les paroles oblige à garder le lecteur ouvert à l'écran. La barre d'état n'en affiche pas d'origine.

## Ce que ça fait vraiment
S'injecte dans System UI et affiche les paroles mot à mot, avec traduction et mode duo.
Des plugins séparés fournissent les paroles selon le lecteur.
Police, position, logo et animations sont réglables.

## Comment c'est branché
```mermaid
flowchart TD
  XP["xposed/src - hook System UI"] --> SBL["lyric/statusbarlyric"]
  SBL --> VW["lyric/view"]
  VW --> ST["lyric/style"]
  BR["lyric/bridge - plugins"] --> VW
  UI["ui/src - réglages"] --> BR
  UI --> CM["common/src"]
```

## Essayer
Aucune commande documentée : installer l'APK, activer le module dans LSPosed sur System UI, redémarrer, puis ajouter un plugin.

## Coût et pièges
Gratuit, mais il faut Android 9 ou plus, un accès root et LSPosed. Modifier System UI peut déstabiliser le téléphone.

## Ce que ce n'est pas
Ce n'est pas un lecteur de musique, et il ne fonctionne pas sans root. La prise en charge d'un lecteur dépend d'un plugin ou d'une intégration native.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer, car c'est une personnalisation Android rootée sans rapport avec ton métier.

