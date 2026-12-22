---
schema: 1
depot: fish2018/webhtv
source_readme_sha: 932955a57c32b008
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft]
verdict: ignorer
---

# fish2018/webhtv

> **Application** vidéo Android dérivée de FongMi/CatVod, avec pages d'accueil web personnalisables.

## Le problème
Les applications de ce type offrent une page d'accueil figée, difficile à adapter.

## Ce que ça fait vraiment
Transforme l'accueil en page HTML/JavaScript appelant des fonctions natives (recherche, lecture, proxy). Ajoute gestion à distance, synchronisation, santé des sites et scripts utilisateur, avec moteurs JS et Python.

## Comment c'est branché
```mermaid
flowchart TD
  A["app/src"] --> C["catvod/src"]
  C --> Q["quickjs/src"]
  C --> P["chaquo/src"]
  A --> N["third_party/mpv-player-jni"]
  A --> W["webhome-devkit"]
  A --> R["serveur relais distant"]
```

## Essayer
```bash
git clone https://github.com/fish2018/webhtv.git
cd webhtv
printf 'sdk.dir=%s\n' "$ANDROID_HOME" > local.properties
bash gradlew :app:assembleMobileArm64_v8aDebug
```

## Coût et pièges
Chaîne de build lourde (JDK 21, Android SDK 37, Python 3.10). Sources de contenus à fournir soi-même, avec des risques de droits d'auteur.

## Ce que ce n'est pas
N'inclut aucune vidéo, chaîne ou source. Présentée pour l'étude, sans service commercial.

## Alternatives
FongMi (TV) : la base amont.

## Pour toi
À ignorer : lecteur multimédia de salon, sans lien avec la data ou le MLOps.

