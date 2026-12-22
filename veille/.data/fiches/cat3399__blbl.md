---
schema: 1
depot: cat3399/blbl
source_readme_sha: 7130793f13c3dfd4
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [compte à créer]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence non déclarée, mainteneur unique, dépend d'un SaaS]
verdict: ignorer
---

# cat3399/blbl

> **Client Android Bilibili non officiel pour tablettes, téléviseurs et autoradios à télécommande.**

## Le problème
L'application officielle convient mal à la télécommande et aux vieux Android.
Les écrans de TV et de voiture restent mal servis.

## Ce que ça fait vraiment
Navigation par barre latérale : recherche, recommandations, catégories, abonnements, direct, compte.
Lecture avec Media3 ou Ijkplayer, choix de résolution, codec, vitesse, sous-titres et commentaires défilants.
Connexion par QR code, dès Android 5.

## Comment c'est branché
```mermaid
flowchart TD
  main["MainActivity.kt"] --> video["VideoDetailActivity.kt"]
  video --> player["PlayerActivity.kt"]
  player --> danmaku["DanmakuEngine.kt"]
  video --> api["BiliApi.kt"]
  api --> net["BiliClient.kt"]
  player --> prefs["AppPrefs.kt"]
```

## Essayer
```bash
./gradlew assembleDebug
./gradlew assembleRelease
```

## Coût et pièges
JDK 17 et SDK Android 36 pour compiler.
Une mise à jour par lien direct codé en dur est active en phase de test.

## Ce que ce n'est pas
Ce n'est pas un client autorisé par Bilibili.
Sans licence, la réutilisation du code n'est pas permise ; l'auteur dit l'avoir fait écrire par Codex et copié une autre interface.

## Alternatives
Le README cite BBLL et PiliPlus comme sources d'inspiration, sans les comparer.

## Pour toi
À ignorer : client de loisir non officiel et sans licence, rien à réutiliser pour un profil data / IA.

