---
schema: 1
depot: koush/scrypted
source_readme_sha: 831b3d79588280cb
ecrite_le: 2026-12-19
nature: service
deploiement: autre
prerequis: [aucun]
cout: gratuit
maturite: éprouvé
gouvernance: une personne
alertes: [licence à vérifier, mainteneur unique]
verdict: ignorer
---

# koush/scrypted

> Plateforme et NVR domestique qui diffuse des caméras vers HomeKit, Google Home et Alexa.

## Le problème
Les caméras de surveillance ont des protocoles variés et un flux lent vers les assistants domestiques.

## Ce que ça fait vraiment
Serveur d'intégration vidéo avec détections intelligentes et streaming à faible latence, étendu par des plugins (par exemple HomeKit). Le README fourni se limite à renvoyer vers la documentation d'installation et à expliquer le débogage de plugins dans VS Code.

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.
```mermaid
flowchart LR
  CAM["Caméras"] --> SRV["Serveur Scrypted"]
  SRV --> PL["Plugins (ex. plugins/homekit)"]
  PL --> HK["HomeKit, Google Home, Alexa"]
  SDK["Plugin SDK"] --> PL
```

## Essayer
```bash
git clone https://github.com/koush/scrypted
cd scrypted
./npm-install.sh
code plugins/homekit
```

## Coût et pièges
Gratuit. L'installation est décrite dans une documentation externe, non lue ici. Node nécessaire pour développer. Licence présente mais non identifiée par GitHub : à lire avant tout usage commercial.

## Ce que ce n'est pas
Ce n'est pas un outil d'analyse vidéo pour l'IA : c'est de l'intégration domotique. Le README ne dit rien des modèles de détection utilisés.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer pour un profil data, IA ou MLOps : c'est un produit domotique dont le README ne documente pas la partie détection.

