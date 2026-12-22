---
schema: 1
depot: Eanya-Tonic/CCTV_Viewer
source_readme_sha: 8281e4ca6859d316
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique, dernier commit ancien]
verdict: ignorer
---

# Eanya-Tonic/CCTV_Viewer

> **Application Android TV** affichant les chaînes chinoises en ligne avec une télécommande.

## Le problème
Les sites des chaînes ne sont pas utilisables avec une télécommande sur un boîtier TV.

## Ce que ça fait vraiment
Charge les pages web des chaînes CCTV et provinciales dans une WebView.
Changement de chaîne par flèches ou chiffres, infos de programme affichées.
Noyau X5 de Tencent en option pour les vieux appareils.

## Comment c'est branché
```mermaid
flowchart TD
  ld["LoadingActivity"] --> ma["MainActivity"]
  ma --> epg["EpgRepository"]
  ma --> x5["X5Kernel"]
  ma --> se["SettingsActivity"]
  se --> dl["DownloadActivity"]
  dl --> x5
```

## Essayer
```bash
# Aucune commande documentée : télécharger l'APK depuis Releases.
```

## Coût et pièges
Gratuit (MIT). Le noyau X5 implique la politique de confidentialité de Tencent et peut provoquer des redémarrages en boucle.
Dépend de pages web tierces qui peuvent changer.

## Ce que ce n'est pas
Pas un fournisseur de flux : il affiche des sites existants.
Orienté public sinophone.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Ignorer : un lecteur de télévision chinoise, sans rapport avec ton métier.

