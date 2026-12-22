---
schema: 1
depot: RxNaison/Epson-Waste-Reset
source_readme_sha: e6d138e079096400
ecrite_le: 2026-12-22
nature: outil
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: ignorer
---

# RxNaison/Epson-Waste-Reset

> **Utilitaire C++** qui remet à zéro le compteur de tampon encreur des imprimantes Epson.

## Le problème
Quand le compteur d'encre usagée sature, l'imprimante s'arrête, et les clés de réinitialisation sont payantes ou douteuses.

## Ce que ça fait vraiment
Détecte l'imprimante en USB ou par réseau, lit les compteurs, demande confirmation, écrit en EEPROM puis relit pour vérifier.
Base d'environ 1450 modèles, mode `--dry-run`, sortie `--json` et API C.

## Comment c'est branché
```mermaid
flowchart TD
  MN["cli/main.cpp"] --> RS["cli/reset.cpp"]
  RS --> SE["src/session.cpp"]
  SE --> DB["database.json"]
  SE --> D4["d4session.cpp"]
  D4 --> EX["executor.cpp"]
  EX --> US["usb_libusb.cpp"]
  EX --> SN["snmp.cpp"]
```

## Essayer
```bash
cmake -B build
cmake --build build --config Release
ewr --status
```

## Coût et pièges
Gratuit ; `sudo` requis sous Linux et macOS. Une mauvaise écriture peut dérégler l'imprimante, et le tampon physique reste saturé d'encre.

## Ce que ce n'est pas
Pas une recharge d'encre ni un remplacement de la boîte de maintenance à puce.
`--force-yes` contourne les garde-fous : à éviter.

## Alternatives
- reinkpy : projet source de la base, couvre le même protocole.
- reink : travail d'origine pour les anciens Stylus.

## Pour toi
Ignorer : dépannage matériel utile si ton Epson se bloque, mais sans lien avec la data ou l'IA.

