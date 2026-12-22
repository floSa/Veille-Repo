---
schema: 1
depot: tiann/KernelSU
source_readme_sha: 8086c29fc84a1885
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence copyleft]
verdict: ignorer
---

# tiann/KernelSU

> **Solution de root** intégrée au noyau Android, pour utilisateurs avancés gérant leur propre appareil.

## Le problème
Obtenir et contrôler les droits root sur Android sans cadre expose à un accès large et mal maîtrisé. KernelSU place cette gestion dans le noyau.

## Ce que ça fait vraiment
Gère `su` et les accès root côté noyau, avec des profils par application pour les restreindre. Un système de modules à métamodules modifie le système sans l'altérer. Une application manager et un démon dialoguent avec le noyau ; il y a aussi des contrôles SELinux et un journal superutilisateur.

## Comment c'est branché
```mermaid
flowchart TD
  U["Utilisateur"] --> APP["Manager app MainActivity.kt"]
  APP --> JNI["jni.cc"]
  JNI --> API["supercall.h"]
  CLI["ksud cli.rs"] --> API
  API --> DIS["dispatch.c"]
  DIS --> ALW["allowlist.c"]
  DIS --> PRO["app_profile.c"]
```

## Essayer
Aucune commande documentée dans le README, qui renvoie au site officiel pour l'installation et la compilation.

## Coût et pièges
Support officiel des appareils GKI 2.0 (noyau 5.10+), architectures arm64-v8a et x86_64 ; les noyaux plus anciens se compilent à la main. Le README avertit que des noyaux récents provoquent un échec et un possible kernel panic sur x86_64.

## Ce que ce n'est pas
Ce n'est pas une application installable sans toucher au système. Un appareil mal préparé peut devenir inutilisable, et le root affaiblit les garanties de sécurité du téléphone.

## Alternatives
- Magisk : l'outil de root cité par le README, pour une approche différente du noyau.

## Pour toi
À ignorer en contexte professionnel, car il s'agit de modification bas niveau d'Android sans rapport avec la data ou l'IA.

