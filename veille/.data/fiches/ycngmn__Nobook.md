---
schema: 1
depot: ycngmn/Nobook
source_readme_sha: 7692091cfe0d1924
ecrite_le: 2026-12-22
nature: app
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, archivé]
verdict: ignorer
---

# ycngmn/Nobook

> **Application Android** légère affichant Facebook sans publicités ni suggestions, avec téléchargement de médias.

## Le problème
L'application Facebook impose publicités et publications suggérées.
Enregistrer une photo ou une vidéo n'est pas toujours direct.

## Ce que ça fait vraiment
Elle affiche Facebook dans une vue web et filtre les contenus sponsorisés et suggérés.
Elle permet de télécharger les médias.

## Comment c'est branché
```mermaid
flowchart TD
  SG["settings.gradle.kts"] --> AB["app/build.gradle.kts"]
  BG["build.gradle.kts"] --> AB
  LV["gradle/libs.versions.toml"] --> AB
  AB --> SRC["app/src"]
  PG["app/proguard-rules.pro"] --> SRC
```

## Essayer
```bash
git clone https://github.com/ycngmn/Nobook.git
cd Nobook
```
Puis ouvrir et lancer le projet dans Android Studio.

## Coût et pièges
Gratuit. Il faut Android Studio pour compiler. Le dépôt est archivé, donc les filtres ne suivront plus les changements de Facebook.

## Ce que ce n'est pas
Pas un client officiel ni une API. Un filtrage dans une vue web reste fragile.

## Alternatives
Aucune citée dans le README.

## Pour toi
À ignorer, car le projet est archivé et sans lien avec la data ou l'IA.

