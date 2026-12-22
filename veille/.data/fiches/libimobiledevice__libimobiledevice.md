---
schema: 1
depot: libimobiledevice/libimobiledevice
source_readme_sha: 5f456c7850026c61
ecrite_le: 2026-12-22
nature: bibliothèque
deploiement: compilation
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# libimobiledevice/libimobiledevice

> **Bibliothèque C multiplateforme qui parle les protocoles natifs des appareils iOS.**

## Le problème
Sans outils Apple, Linux ne sait ni sauvegarder un iPhone ni lire ses fichiers ou ses journaux.

## Ce que ça fait vraiment
Sans jailbreak ni bibliothèque propriétaire : accès aux fichiers, sauvegarde et restauration, gestion des applications, journal système, diagnostics, captures d'écran. Livre des outils en ligne de commande et des liaisons Python en Cython.

## Comment c'est branché
```mermaid
flowchart TD
  tools["tools/"] --> idev["src/idevice.c"]
  cy["cython/imobiledevice.pyx"] --> idev
  idev --> lock["src/lockdown.c"]
  lock --> afc["src/afc.c"]
  lock --> bak["src/mobilebackup2.c"]
  afc --> plist["property_list_service.c"]
  plist --> svc["src/service.c"]
```

## Essayer
```bash
git clone https://github.com/libimobiledevice/libimobiledevice.git
cd libimobiledevice
./autogen.sh
make
sudo make install
```

## Coût et pièges
Plusieurs dépendances à installer, dont libtatsu à compiler soi-même, et usbmuxd. LGPL-2.1. Certaines fonctions exigent l'image développeur montée. 850 issues ouvertes.

## Ce que ce n'est pas
Pas un outil Apple officiel, et l'API n'est pas documentée : le README renvoie au code des utilitaires.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer sauf besoin d'extraire des données d'un parc iOS depuis Linux, cas rare en data ou MLOps.

