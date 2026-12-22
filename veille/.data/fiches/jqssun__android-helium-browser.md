---
schema: 1
depot: jqssun/android-helium-browser
source_readme_sha: ca32a30bdc783923
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# jqssun/android-helium-browser

> Navigateur Android basé sur Chromium et Vanadium, avec extensions, pour utilisateurs soucieux de vie privée.

## Le problème
Les navigateurs Android courants n'acceptent pas les extensions de bureau.

## Ce que ça fait vraiment
Il installe des extensions depuis les boutiques Chrome, Opera ou Edge, ou depuis un fichier local.
Il reprend les correctifs de Vanadium et en ajoute, dont la prise en charge de Manifest V2.
Le dépôt fournit les scripts de compilation, pas le code de Chromium.
Le projet s'appelle désormais Titanium.

## Comment c'est branché
```mermaid
flowchart TD
  common["common.sh"] --> build["build.sh"]
  patch["patch.sh"] --> build
  args["args.gn"] --> build
  bun["extensions/bundle.py"] --> gn["extensions/BUILD.gn"]
  gn --> build
```

## Essayer
```shell
gh attestation verify *.apk -R jqssun/android-titanium-browser
```

## Coût et pièges
Gratuit ; compiler soi-même demande un fork, GitHub Actions ou une machine Ubuntu et sa propre clé de signature.

## Ce que ce n'est pas
Pas l'équivalent de GrapheneOS avec Vanadium, que le README recommande pour une meilleure protection.
Sans lien avec Helium pour Linux.

## Alternatives
- Vanadium avec GrapheneOS : pour un durcissement au niveau du système.

## Pour toi
À ignorer : choix personnel de navigateur, sans usage en data ou IA.

