---
schema: 1
depot: MultiMote/niimblue
source_readme_sha: 2d6487f870c787ed
ecrite_le: 2026-12-19
nature: app
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# MultiMote/niimblue

> Application web pour concevoir et imprimer des étiquettes sur imprimantes NIIMBOT, via Bluetooth ou USB.

## Le problème
Les imprimantes d'étiquettes NIIMBOT passent par une application mobile propriétaire. Pas d'éditeur libre dans le navigateur.

## Ce que ça fait vraiment
Éditeur d'étiquettes dans le navigateur, aperçu avec algorithmes de post-traitement, enregistrement et import/export, import ZPL. Connexion Bluetooth ou USB. Les données restent dans le navigateur. Applications autonomes Android (Capacitor) et Windows (Tauri).

## Comment c'est branché
Schéma simplifié d'après la fiche, sans diagramme fourni.

```mermaid
flowchart LR
    A["Éditeur d'étiquettes"] --> B["Aperçu et post-traitement"]
    B --> C["NiimBlueLib"]
    C --> D["Bluetooth ou USB"]
    D --> E["Imprimante NIIMBOT"]
    A --> F["Stockage navigateur"]
```

## Essayer
```bash
git clone https://github.com/MultiMote/niimblue.git
npm i
npm run dev
npm run build
```

## Coût et pièges
Gratuit. Il faut une imprimante NIIMBOT. HTTPS obligatoire hors localhost pour le Bluetooth ou l'USB.

## Ce que ce n'est pas
Pas un logiciel multi-marques. Pas un service : des instances publiques existent mais le README ne garantit rien sur elles. Protocole décrit comme « le plus complet », sans mesure fournie.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
Hors périmètre data/IA/MLOps ; à garder de côté si tu possèdes une NIIMBOT, sinon à ignorer sans regret.

