---
schema: 1
depot: SysAdminDoc/HushGram
source_readme_sha: 8339477e37d50c30
ecrite_le: 2026-12-22
nature: extension
deploiement: autre
prerequis: [service tiers, compte à créer]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# SysAdminDoc/HushGram

> **Patchs Morphe** pour Instagram Android, pour masquer publicités et suggestions et ajouter des réglages.

## Le problème
L'application officielle impose publicités, suggestions et traceurs, sans réglages pour les couper.

## Ce que ça fait vraiment
Applique 217 patchs sur un APK Instagram fourni par l'utilisateur, directement sur le téléphone.
Ajoute un écran de réglages : masquage de Meta AI et des publicités, nettoyage des liens partagés, téléchargement de reels et stories, consultation sans apparaître dans la liste des vues.
La plupart des options sont désactivées au départ.

## Comment c'est branché
```mermaid
flowchart TD
  STUB["patches/stub"] --> SRC["patches/src"]
  SH["extensions/shared"] --> IG["extensions/instagram"]
  IG --> SRC
  SRC --> REL["scripts/release"]
  REL --> BUNDLE["patches-bundle.json"]
  REL --> LIST["patches-list.json"]
```

## Essayer
Aucune commande dans le README. On installe Morphe Manager 2.11.0 ou plus, on ajoute la source `github.com/SysAdminDoc/HushGram`, puis on patche Instagram 459.0.0.47.68.

## Coût et pièges
Les conditions de Meta interdisent les applications modifiées : le compte peut être désactivé. Il faut désinstaller l'Instagram officiel et sauvegarder la clé de signature.

## Ce que ce n'est pas
Ni un APK prêt à installer ni un projet lié à Meta ou Morphe. Ne publie ni ne suit à ta place. Lié à une version précise d'Instagram.

## Alternatives
- Hushfacebook : la même démarche pour Facebook, base de HushGram.

## Pour toi
Ignorer : aucun apport data ou IA, et un risque réel pour ton compte.

