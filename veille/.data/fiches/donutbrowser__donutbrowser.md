---
schema: 1
depot: donutbrowser/donutbrowser
source_readme_sha: 19aaab2b64c89fd5
ecrite_le: 2026-12-19
nature: app
deploiement: binaire
prerequis: [aucun]
cout: freemium
maturite: utilisable
gouvernance: entreprise
alertes: [licence copyleft]
verdict: ignorer
---

# donutbrowser/donutbrowser

> Navigateur anti-détection avec profils isolés, empreintes, proxys et API locale, pour gérer plusieurs comptes.

## Le problème
Les sites relient les comptes issus d'un même appareil, et un bannissement peut tous les emporter.

## Ce que ça fait vraiment
Chaque profil a son empreinte (posée par Wayfern, un fork de Chromium), ses cookies et son proxy ou VPN. Vérifie la cohérence fuseau/langue avant lancement, synchronise les actions entre profils, expose une API REST locale (127.0.0.1:10108) et un endpoint CDP pour Playwright, Puppeteer, Selenium ; se connecte à des agents par MCP.

## Comment c'est branché
```mermaid
flowchart LR
  U["Application Donut"] --> W["Wayfern : Chromium à empreinte"]
  U --> P["Proxy ou VPN par profil"]
  U --> R["API REST 127.0.0.1:10108"]
  R --> C["Endpoint CDP : Playwright"]
  U --> M["MCP : agents IA"]
  U --> S["Sync optionnelle"]
```

## Essayer
```bash
brew install --cask donut
curl -fsSL https://donutbrowser.com/install.sh | sh
flatpak install --user https://repo.donutbrowser.com/flatpak/com.donutbrowser.DonutBrowser.flatpakref
```

## Coût et pièges
La gestion de profils est gratuite ; l'automatisation du navigateur, le MCP distant et l'agent intégré exigent un plan payant. Les dépôts apt et rpm ne sont pas signés GPG. Intel Mac non pris en charge. Licence AGPL-3.0.

## Ce que ce n'est pas
Pas un outil de scraping gratuit : l'automatisation est payante. Il sert à contourner la détection d'appareil, ce qui peut enfreindre les conditions d'usage de certains sites.

## Alternatives
Aucune alternative nommée dans le README.

## Pour toi
À ignorer : l'automatisation utile à un profil data est payante et l'usage central (multi-comptes furtifs) sort du travail data / IA / MLOps.

