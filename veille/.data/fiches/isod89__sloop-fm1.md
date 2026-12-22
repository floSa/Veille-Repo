---
schema: 1
depot: isod89/sloop-fm1
source_readme_sha: 298253794f6697fa
ecrite_le: 2026-12-22
nature: outil
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: expérimental
gouvernance: une personne
alertes: [licence copyleft, mainteneur unique]
verdict: ignorer
---

# isod89/sloop-fm1

> **Firmware** libre transformant le synthétiseur M-VAVE FM-1 en groovebox quatre pistes, pour musiciens.

## Le problème
Le firmware d'origine limite le FM-1 à un usage de synthétiseur.
Ce remplacement ajoute boîte à rythmes, séquenceur et effets joués en direct.

## Ce que ça fait vraiment
Trois synthés et une batterie de 16 sons, douze moteurs de synthèse, 153 sons, 37 kits.
Séquenceur avec verrouillage de paramètres, 27 effets en direct, audio USB, MIDI et horloge.
Un éditeur web gère motifs, échantillons, sauvegardes et installation.

## Comment c'est branché
```mermaid
flowchart TD
  MAIN["firmware/src/main.c"] --> SEQ["firmware/src/seq.c"]
  MAIN --> UI["firmware/src/ui.c"]
  SEQ --> ENG["firmware/src/engines.c"]
  ENG --> FX["firmware/src/audio.c fx.c"]
  FX --> HAL["firmware/hal/"]
  WEB["web/fm1ota.js"] --> LOAD["firmware/loader/"]
```

## Essayer
Aucune commande dans la partie du README fournie : l'installation passe par le navigateur et l'éditeur web.

## Coût et pièges
Gratuit, mais il faut posséder un FM-1. Statut bêta, installation à tes risques ; fais une sauvegarde, le retour au firmware officiel passe par M-UPGRADE.

## Ce que ce n'est pas
Pas un logiciel pour ordinateur ni un produit officiel M-VAVE.
Basé sur Felucca de Leo Kuroshita, il n'a pas de motifs d'usine : tout est à jouer.

## Alternatives
- Felucca : la base dont SLOOP dérive.

## Pour toi
À ignorer pour un profil data ou IA : c'est du firmware audio pour un appareil précis, sans lien avec ce métier.

