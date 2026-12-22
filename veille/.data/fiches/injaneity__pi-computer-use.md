---
schema: 1
depot: injaneity/pi-computer-use
source_readme_sha: a3e0a2af0b4ca7e8
ecrite_le: 2026-12-22
nature: extension
deploiement: npm
prerequis: [Node]
cout: gratuit
maturite: utilisable
gouvernance: une personne
alertes: [mainteneur unique]
verdict: surveiller
---

# injaneity/pi-computer-use

> **Extension** pour l'agent Pi qui lui permet de piloter des applications de bureau.

## Le problème
Un agent ne peut rien faire d'un logiciel sans API ni ligne de commande.
La seule interface disponible est alors l'écran.

## Ce que ça fait vraiment
Donne à l'agent des outils pour lister les fenêtres, observer, chercher un bouton, cliquer, saisir et attendre.
Les observations sont immuables et liées à un état ; `act_ui` vérifie l'effet et renvoie un différentiel.
Un backend par système parle à un pont natif en Swift (macOS) ou Rust (Windows, Linux).

## Comment c'est branché
```mermaid
flowchart TD
  A["extensions/computer-use.ts"] --> B["src/runtime.ts"]
  B --> D["src/actions.ts"]
  B --> E["src/state.ts"]
  D --> I["src/platform/index.ts"]
  I --> J["platform/macos/backend.ts"]
  I --> L["platform/linux/backend.ts"]
  J --> M["native/macos/bridge.swift"]
```

## Essayer
```bash
pi install npm:@injaneity/pi-computer-use
```

## Coût et pièges
Extension gratuite ; le modèle utilisé par Pi reste à ta charge. macOS 14 minimum, avec accès Accessibilité et Enregistrement d'écran.
Sous Wayland natif, seules les actions sémantiques marchent ; WSL n'est pas documenté.

## Ce que ce n'est pas
Ne remplace ni une API ni un serveur MCP quand ils existent.
Ne fonctionne qu'avec l'agent Pi. Un agent qui clique sur ton bureau agit avec tes droits.

## Alternatives
Aucune nommée dans le README.

## Pour toi
À surveiller : la conception (états, vérification des actions) est instructive pour qui bâtit des agents, mais l'intérêt direct suppose d'utiliser Pi.

