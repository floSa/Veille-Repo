---
schema: 1
depot: termux/termux-api
source_readme_sha: 8939181bb8c6d1ee
ecrite_le: 2026-12-22
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: communauté
alertes: [licence non déclarée]
verdict: ignorer
---

# termux/termux-api

> **Application Android** qui expose les API du téléphone aux scripts en ligne de commande Termux.

## Le problème
Depuis un terminal Android, les fonctions du téléphone ne sont pas accessibles aux scripts.

## Ce que ça fait vraiment
Le binaire client ouvre deux sockets et les transmet à un récepteur de diffusion Android.
L'application relie l'entrée et la sortie à la classe d'API concernée.
Les scripts clients sont fournis par le paquet `termux-api`.

## Comment c'est branché
```mermaid
flowchart TD
  CLI["client termux-api"] --> RCV["TermuxApiReceiver"]
  RCV --> SRC["app/src"]
  SRC --> OUT["socket de sortie"]
  OUT --> CLI
  ABG["app/build.gradle"] --> SRC
  KEY["testkey_untrusted.jks"] --> ABG
```

## Essayer
```bash
/system/bin/am broadcast ${BROADCAST_RECEIVER} --es socket_input ${INPUT_SOCKET} --es socket_output ${OUTPUT_SOCKET}
```
C'est le mécanisme interne décrit ; l'application s'installe depuis F-Droid.

## Coût et pièges
Elle doit être signée avec la même clé que Termux ; changer de source d'installation impose de tout désinstaller.
309 issues ouvertes au catalogue.

## Ce que ce n'est pas
Pas autonome : sans l'application Termux principale, elle ne sert à rien.
Aucune licence déclarée d'après le catalogue.

## Alternatives
Aucune nommée dans le README.

## Pour toi
Sans intérêt data ou IA, sauf si tu automatises des capteurs d'un téléphone Android.

