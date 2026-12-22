---
schema: 1
depot: ximeiorg/Xime
source_readme_sha: d4412f811cb020a1
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# ximeiorg/Xime

> **Clavier Android** pour saisir le chinois en wubi ou pinyin, bâti sur le moteur Rime.

## Le problème
Les claviers chinois courants gèrent mal le wubi ou imposent le cloud.

## Ce que ça fait vraiment
Il propose wubi 86/98, pinyin et schémas personnalisés, avec clavier complet, T9, manuscrit et clavier flottant.
La dictée fonctionne hors ligne (zipformer2), et un modèle transformer prédit le texte.
Des plugins Lua ajoutent emojis, reconnaissance vocale en ligne et synchronisation du presse-papiers.

## Comment c'est branché
```mermaid
flowchart TD
  app["app/src"] --> plug["plugin-core/src"]
  app --> lex["lexicon-core/src"]
  plug --> asr["plugins/funasr-asr"]
  plug --> clip["plugins/s3-clipboard-sync"]
  sdk["docs/sdk manifest.schema.json"] --> plug
```

## Essayer
```bash
git clone --recursive https://github.com/ximeiorg/Xime.git
./gradlew assembleRelease
```

## Coût et pièges
Android 9 minimum. Des plugins en ligne (FunAsr, Volc) et la synchronisation envoient des données à des services tiers.
Un clavier voit tout ce que tu tapes : vérifie les plugins activés.

## Ce que ce n'est pas
Ce n'est pas un clavier multilingue généraliste : il vise la saisie chinoise, avec une priorité au wubi.
Les versions Windows et Linux sont des projets séparés.

## Alternatives
- Trime : cité comme référence de configuration Rime.
- fcitx5-android : cité comme référence de disposition de clavier.

## Pour toi
À ignorer hors saisie chinoise ; seul l'usage d'onnxruntime sur mobile pour la dictée et la prédiction pourrait inspirer.

