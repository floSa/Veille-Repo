---
schema: 1
depot: freestylefly/WeChatBridge
source_readme_sha: 5d5c4287dc876a8b
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: []
verdict: ignorer
---

# freestylefly/WeChatBridge

> Application qui envoie des discussions WeChat sélectionnées vers un agent IA, Obsidian ou un dossier.

## Le problème
Le menu « transférer vers d'autres apps » de WeChat n'affiche que les applications avec extension de partage ; la plupart des agents IA n'y sont pas.

## Ce que ça fait vraiment
Ajoute douze entrées de partage : Codex, Claude, Doubao, Obsidian, dossier, presse-papiers, application personnalisée. Colle l'archive du chat avec un prompt de scénario. Ne lit pas la base de WeChat : il part du ZIP exporté par WeChat 4.1.13 ou plus (macOS).

## Comment c'est branché
```mermaid
flowchart LR
  A["Chats WeChat"] --> B["Merge-forward"]
  B --> C["WeChatBridge"]
  C --> D["AI Agent"]
  C --> E["Obsidian / dossier"]
  C --> F["Presse-papiers"]
  C --> G["App personnalisée"]
```

## Essayer
```bash
git clone https://github.com/freestylefly/WeChatBridge.git
cd WeChatBridge/macos
swift test
CONFIG=release Scripts/make-app.sh
Scripts/install-dev-build.sh
```

## Coût et pièges
Gratuit. Binaires distribués via Lanzou avec mot de passe d'extraction. Build source : Xcode 16 et Swift 6. Permissions d'enregistrement d'écran et d'accessibilité demandées. Sponsors présents dans le README.

## Ce que ce n'est pas
Pas un client WeChat ni un bot. Il ne fonctionne qu'avec la fonction de transfert de WeChat récent ; macOS est la plateforme principale (Windows, Android et iOS beta existent).

## Alternatives
Aucune alternative nommée dans le README (le projet dérive de Dukou).

## Pour toi
À ignorer : utile seulement si tu vis dans WeChat et veux résumer des groupes, ce qui est hors de ton périmètre data/MLOps.

